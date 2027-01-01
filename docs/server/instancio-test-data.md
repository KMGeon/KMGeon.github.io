---
layout: post
title: "Instancio로 테스트 데이터 자동 생성하기"
date: 2025-08-21
category: Server
tags: ["Instancio", "Java", "JUnit", "테스트", "Spring Boot"]
excerpt: "필드가 많은 객체를 대신 채워 주는 Instancio의 기본 사용법, 값 지정, 모델 재사용, JUnit 5·스프링 연동 정리"
permalink: /instancio-test-data/
---

## Instancio를 쓰는 이유

Instancio는 Java 단위 테스트에서 테스트 데이터를 대신 만들어 주는 라이브러리입니다. 필드가 많은 객체를 테스트마다 손으로 채우는 작업을 줄여 줍니다.

- **객체를 통째로 생성**: 중첩 객체, 컬렉션, 제네릭 타입까지 값을 채웁니다.
- **매번 다른 값**: 실행할 때마다 랜덤 값이 들어가 더 넓은 입력을 확인합니다.
- **재현 가능**: 실패한 테스트의 시드(seed, 랜덤 값을 정하는 시작 숫자)를 지정하면 같은 데이터가 다시 나옵니다.
- **프로덕션 코드 변경 없음**: 테스트 의존성만 추가하면 됩니다.

> 이 글의 코드는 Instancio 5.4.1 기준입니다. 최신 버전은 [Maven Central](https://central.sonatype.com/artifact/org.instancio/instancio-junit)에서 확인해 주세요. 6.x에서는 `@InstancioSource`가 사라지는 등 바뀐 부분이 있습니다.

## 설치

JUnit 5를 쓰면 `instancio-junit` 하나만 추가합니다. `instancio-core`는 함께 따라옵니다.

```xml
<dependency>
    <groupId>org.instancio</groupId>
    <artifactId>instancio-junit</artifactId>
    <version>5.4.1</version>
    <scope>test</scope>
</dependency>
```

JUnit 4나 TestNG처럼 다른 테스트 도구를 쓰면 `instancio-core`만 추가합니다.

| Java 버전 | 지원 기능 |
| --- | --- |
| 8 이상 | 기본 기능 |
| 16 이상 | Record 생성 |
| 17 이상 | Sealed 클래스·인터페이스 생성 |

## 기본 사용법

### 객체 만들기

```java
// 객체 하나
Person person = Instancio.create(Person.class);

// 리스트
List<Person> persons = Instancio.createList(Person.class);

// 크기를 지정한 리스트
List<Person> tenPersons = Instancio.ofList(Person.class)
    .size(10)
    .create();

// 스트림: 끝없이 나오므로 limit()이 필요합니다
List<Person> hundredPersons = Instancio.stream(Person.class)
    .limit(100)
    .collect(Collectors.toList());
```

### 제네릭 타입 만들기

`List<Person>`처럼 타입 정보가 더 필요하면 `TypeToken`을 씁니다. 끝의 `{}`가 있어야 타입 정보가 남습니다.

```java
Map<String, List<Address>> addressMap = Instancio.create(
    new TypeToken<Map<String, List<Address>>>() {});
```

## 원하는 값 지정하기

아래 예제는 `import static org.instancio.Select.*;`를 사용합니다.

### set() - 고정 값

```java
Person person = Instancio.of(Person.class)
    .set(field(Person::getCountry), "South Korea")
    .set(field(Phone::getCountryCode), "+82")
    .create();
```

### generate() - 조건에 맞는 랜덤 값

```java
Person person = Instancio.of(Person.class)
    .generate(field(Person::getName), gen -> gen.string().minLength(5))
    .generate(field(Person::getEmail), gen -> gen.net().email())
    .generate(field(Person::getAge), gen -> gen.ints().range(18, 65))
    .generate(field(Person::getBirthDate), gen -> gen.temporal().localDate().past())
    .generate(field(Person::getPhones), gen -> gen.collection().size(3))
    .generate(field(Person::getStatus),
              gen -> gen.enumOf(Status.class).excluding(Status.DELETED))
    .create();
```

### supply() - 직접 만든 값

```java
Person person = Instancio.of(Person.class)
    // Supplier: 시드로 재현되지 않습니다
    .supply(all(LocalDateTime.class), () -> LocalDateTime.now())
    // Generator: 넘겨받은 random을 쓰면 시드로 재현됩니다
    .supply(field(Person::getCode), random -> "CODE-" + random.intRange(1000, 9999))
    .create();
```

### ignore(), withNullable()

```java
Person person = Instancio.of(Person.class)
    .ignore(field(Person::getId))                // 값을 채우지 않음
    .withNullable(field(Person::getMiddleName))  // 가끔 null이 들어감
    .create();
```

### filter(), withUnique()

```java
// 짝수만
List<Integer> evenNumbers = Instancio.ofList(Integer.class)
    .filter(allInts(), (Integer num) -> num % 2 == 0)
    .create();

// 이메일이 겹치지 않는 사람 100명
List<Person> persons = Instancio.ofList(Person.class)
    .size(100)
    .withUnique(field(Person::getEmail))
    .create();
```

### assign() - 필드끼리 값 맞추기

한 필드의 값에 따라 다른 필드를 정할 때 씁니다.

```java
Person person = Instancio.of(Person.class)
    .generate(field(Person::getAge), gen -> gen.ints().range(1, 80))
    .assign(
        // 이름을 선호 이름으로 복사
        Assign.valueOf(Person::getName).to(Person::getPreferredName),
        // 나이에 따라 구분 값 지정
        Assign.given(Person::getAge)
              .satisfies((Integer age) -> age >= 18)
              .set(field(Person::getAgeGroup), "ADULT"),
        Assign.given(Person::getAge)
              .satisfies((Integer age) -> age < 18)
              .set(field(Person::getAgeGroup), "MINOR")
    )
    .create();
```

값을 변환해서 넣으려면 `as()`를 먼저, 조건인 `when()`을 나중에 붙입니다.

```java
Order order = Instancio.of(Order.class)
    .set(field(Order::getDiscount), 0.0)
    .assign(Assign.valueOf(Order::getTier)
        .to(Order::getDiscount)
        .as((Tier tier) -> 0.15)
        .when((Tier tier) -> tier == Tier.PLATINUM))
    .create();
```

### onComplete() - 다 만든 뒤 계산하기

```java
Order order = Instancio.of(Order.class)
    .generate(field(Order::getItems), gen -> gen.collection().size(3))
    .generate(field(OrderItem::getPrice), gen -> gen.ints().range(1_000, 50_000))
    .generate(field(OrderItem::getQuantity), gen -> gen.ints().range(1, 5))
    .onComplete(all(Order.class), (Order o) -> {
        int total = o.getItems().stream()
            .mapToInt(item -> item.getPrice() * item.getQuantity())
            .sum();
        o.setTotal(total);
    })
    .create();
```

## 선택자로 대상 고르기

같은 타입의 필드가 여러 곳에 있으면 범위(scope)를 좁힙니다.

```java
Person person = Instancio.of(Person.class)
    // 필드 하나
    .set(field(Person::getName), "John")
    // 이름으로 지정
    .set(field(Phone.class, "number"), "010-0000-0000")
    // 조건에 맞는 모든 필드
    .set(fields(f -> f.getName().endsWith("Code")), "X")
    // 같은 Address라도 집과 회사를 구분
    .set(field(Address::getCity).within(scope(Person::getHomeAddress)), "Seoul")
    .set(field(Address::getCity).within(scope(Person::getWorkAddress)), "Busan")
    .create();
```

기본 모드에서는 어떤 대상과도 맞지 않는 선택자가 있으면 `UnusedSelectorException`이 납니다. 오타를 잡아 주는 기능입니다. 필요한 곳만 예외로 두려면 선택자에 `lenient()`를 붙입니다.

## 모델로 재사용하기

여러 테스트가 같은 조건을 쓰면 `Model`로 만들어 두고 필요한 값만 바꿉니다.

```java
Model<Person> adultModel = Instancio.of(Person.class)
    .generate(field(Person::getAge), gen -> gen.ints().range(18, 65))
    .set(field(Person::getCountry), "South Korea")
    .toModel();

Person employee1 = Instancio.of(adultModel)
    .set(field(Person::getName), "김철수")
    .create();

Person employee2 = Instancio.of(adultModel)
    .set(field(Person::getName), "이영희")
    .create();
```

## 커스텀 제너레이터

규칙이 복잡한 값은 `Generator`를 구현합니다.

```java
public class PhoneGenerator implements Generator<Phone> {
    @Override
    public Phone generate(Random random) { // org.instancio.Random
        Phone phone = new Phone();
        phone.setCountryCode(random.oneOf("+1", "+82", "+44"));
        phone.setNumber(random.digits(4) + "-" + random.digits(4));
        return phone;
    }
}
```

```java
Person person = Instancio.of(Person.class)
    .supply(all(Phone.class), new PhoneGenerator())
    .create();
```

## JUnit 5와 함께 쓰기

```java
@ExtendWith(InstancioExtension.class)
class PersonTest {

    // 이 클래스에서만 쓰는 설정
    @WithSettings
    private static final Settings settings = Settings.create()
        .set(Keys.COLLECTION_MIN_SIZE, 2)
        .set(Keys.COLLECTION_MAX_SIZE, 5);

    @Given
    private Person randomPerson; // 필드 주입

    @Test
    void basicTest(@Given UUID id) { // 매개변수 주입
        assertThat(randomPerson).isNotNull();
        assertThat(id).isNotNull();
    }

    @ParameterizedTest
    @InstancioSource(samples = 10) // 매번 다른 데이터로 10번 실행
    void parameterizedTest(Person person) {
        assertThat(person.getName()).isNotBlank();
    }

    @Seed(12345) // 항상 같은 데이터
    @Test
    void reproducibleTest() {
        Order order = Instancio.create(Order.class);
        assertThat(order.getItems()).isNotEmpty();
    }
}
```

`InstancioExtension`을 쓴 테스트가 실패하면 그때 사용한 시드가 출력됩니다. 그 값을 `@Seed`에 넣으면 같은 데이터로 다시 실행할 수 있습니다.

JUnit 4에서는 시드를 직접 꺼냅니다.

```java
Result<Person> result = Instancio.of(Person.class).asResult();
Person person = result.get();
long seed = result.getSeed();
```

## 설정

### 코드에서 설정하기

```java
Settings settings = Settings.create()
    .set(Keys.COLLECTION_MIN_SIZE, 2)
    .set(Keys.COLLECTION_MAX_SIZE, 6)
    .set(Keys.STRING_MIN_LENGTH, 3)
    .set(Keys.STRING_MAX_LENGTH, 10)
    .set(Keys.INTEGER_MIN, 1)
    .set(Keys.INTEGER_MAX, 10000)
    .set(Keys.MAX_DEPTH, 5); // 중첩 객체를 채우는 깊이

Person person = Instancio.of(Person.class)
    .withSettings(settings)
    .create();
```

### 전체에 적용하기

`src/test/resources/instancio.properties` 파일을 만듭니다.

```properties
collection.min.size=2
collection.max.size=6
string.min.length=3
string.max.length=10
max.depth=5
bean.validation.enabled=true
```

설정이 겹치면 아래 순서로 앞의 것이 이깁니다.

1. `withSettings()`로 넘긴 설정
2. `@WithSettings`
3. `instancio.properties`
4. 기본값

### Bean Validation 연동

`BEAN_VALIDATION_ENABLED`를 켜면 `@Size`, `@Email`, `@Min`, `@Max` 같은 제약에 맞는 값을 만듭니다.

```java
public class SignUpRequest {
    @NotNull
    @Size(min = 2, max = 50)
    private String name;

    @Email
    private String email;

    @Min(18)
    @Max(120)
    private Integer age;
}
```

## 스프링 테스트에서 쓰기

### @WebMvcTest

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockitoBean // Spring Boot 3.4 미만은 @MockBean
    private UserService userService;

    @Test
    void shouldCreateUser() throws Exception {
        UserCreationRequest request = Instancio.create(UserCreationRequest.class);

        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated());
    }
}
```

요청 객체에 검증 어노테이션이 있으면 랜덤 문자열이 검증을 통과하지 못합니다. 앞에서 본 Bean Validation 연동을 켜거나 필요한 필드를 직접 지정합니다.

### @DataJpaTest

```java
@DataJpaTest
class UserRepositoryTest {
    @Autowired
    private TestEntityManager entityManager;

    @Autowired
    private UserRepository userRepository;

    @Test
    void shouldFindUserByEmail() {
        User user = Instancio.of(User.class)
            .ignore(field(User::getId)) // DB가 만드는 ID는 비워 둠
            .set(field(User::getEmail), "test@example.com")
            .create();

        entityManager.persistAndFlush(user);

        Optional<User> found = userRepository.findByEmail("test@example.com");
        assertThat(found).isPresent();
    }
}
```

연관 관계가 있는 엔티티는 Instancio가 연관 객체까지 채웁니다. 아직 저장되지 않은 객체를 참조하게 되므로 연관 필드도 `ignore()`로 빼거나 먼저 저장한 객체를 넣습니다.

## 주의할 점

- **필요한 값만 지정합니다.** 모든 필드를 `set()`으로 채우면 랜덤 데이터를 쓰는 의미가 없습니다. 검증에 필요한 값만 지정하면 그 테스트가 무엇을 확인하는지도 드러납니다.
- **랜덤 값에 기대지 않습니다.** 나이나 금액처럼 결과에 영향을 주는 값은 범위를 정합니다. 그러지 않으면 가끔 실패하는 테스트가 됩니다.
- **버전이 바뀌면 시드 결과도 달라질 수 있습니다.** 같은 시드라도 라이브러리 버전이 다르면 데이터가 다를 수 있습니다.
- **현재 시간은 재현되지 않습니다.** `LocalDateTime.now()`처럼 실행 시점에 따라 달라지는 값은 시드로 고정되지 않습니다.
- **큰 객체는 깊이와 크기를 줄입니다.** 중첩이 깊거나 컬렉션이 많으면 `MAX_DEPTH`, `COLLECTION_MAX_SIZE`를 낮추거나 필요 없는 타입을 `ignore()`합니다.

## 참고

- [Instancio 사용자 가이드](https://www.instancio.org/user-guide/)
- [Instancio GitHub](https://github.com/instancio/instancio)

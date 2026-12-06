https://github.com/prothamsarker/SOFTWARE-ENGINEERING_AND_PROJECT-MANAGEMENT/tree/main/ASSIGNMENTS/SPRING%20BOOT%20COGNITIVE%20SKILLS%20ASSESSMENT

---

# Spring Boot Cognitive Skills Assessment

**Protham Sarker**
**IT23027**
ICT Department, Mawlana Bhashani Science and Technology University (MBSTU)

**Topics:** Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API

---

## Q1. Framework

### Issues

1. Missing `@SpringBootApplication`, which is a combination of `@Configuration`, `@EnableAutoConfiguration` and `@ComponentScan`. Without this there is no auto-configuration (so no embedded Tomcat, no `DispatcherServlet` and no `DataSource`) nor component scan (so no `@Component`, `@Service` and/or `@RestController` beans are recognised).
2. Also missing import for `org.springframework.boot.SpringApplication`, a compilation issue.
3. (Also an issue) `args` is not passed to `run(...)`, so command line arguments are overlooked.

### Why it doesn't work

As Spring does not recognise the main source class as a configuration class, no web server or other infrastructure beans are registered. Either an `ApplicationContextException` occurs (for example due to absence of `ServletWebServerFactory`) or a blank context is created and then the application terminates. Neither option results in Spring Boot working as a web application.

### Solution

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation (stereotypes)

### Issues

1. `OrderService` is annotated with `@Repository` but should be `@Service` as it contains business logic. `@Repository` is for the persistence layer and supports conversion of persistence exceptions.
2. `OrderRepository` lacks a stereotype annotation and so is not a Spring bean.

### Why `OrderRepository` can't be injected

Only classes with `@Component` and/or stereotype annotations (`@Service`, `@Repository`, `@Controller` etc.) are recognised by component scan. Since `OrderRepository` is a basic class, no corresponding Spring bean is created. Autowiring then encounters a `NoSuchBeanDefinitionException` which is wrapped in an `UnsatisfiedDependencyException` and prevents the application from running.

### Solution

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {   // constructor injection (preferred)
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

### Issue

A `NullPointerException` is raised in the constructor. Spring indicates that `paymentService` could not be instantiated: `BeanCreationException: Error creating bean with name 'paymentService' ... Instantiation of bean failed`.

### Why

Spring instantiates objects in this sequence: (1) invoke the constructor; (2) perform Dependency Injection (fields and/or setters); (3) execute lifecycle callbacks. Step 1 includes a call to `gateway.init()`. However, the `@Autowired` field is populated in step 2. Thus `gateway` remains `null` at this stage.

### Solution 1: Constructor injection

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;     // already injected when the constructor runs
        this.gateway.init();
    }
}
```

### Solution 2: Lifecycle callback (`@PostConstruct`)

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct                  // runs after dependency injection is complete
    public void init() {
        gateway.init();
    }
}
```

Use `jakarta.annotation.PostConstruct` for Spring Boot 3+, or `javax.annotation.PostConstruct` for Spring Boot 2.

---

## Q4. Dependency Injection (ambiguity)

### Issue

`NoUniqueBeanDefinitionException`: the `Notifier` type bean could not be uniquely identified. Two beans (`emailNotifier` and `smsNotifier`) match this interface. Spring cannot therefore determine which one to inject.

### Solution 1: Annotate the default implementation with `@Primary`

```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

### Solution 2: Include `@Qualifier` at the injection site

```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

Other possible solutions: rename the constructor argument to correspond with the bean name (such as `emailNotifier`). Alternatively, inject a `List<Notifier>` or `Map<String, Notifier>` so that all implementations are used.

---

## Q5. IoC (bean configuration)

### What breaks IoC

`ReportService` instantiates the configuration class itself (`new AppConfig().dataSource()`). Rather than relying on the Spring container to instantiate objects, it is taking over that responsibility, which is the reverse of the Inversion of Control principle. The class should specify its requirements and allow Spring to provide these.

### Why multiple instances are created and the container is bypassed

- `new AppConfig()` is a basic object, not a CGLIB proxied `@Configuration` bean. Consequently, Spring is no longer able to ensure that only one instance is generated. A new `HikariDataSource` (connection pool) is instantiated each time, which is inefficient.
- This object is not under Spring's control. As a result, lifecycle events (for example `close()` on shutdown) are not handled. Property injection, post-processing and features such as AOP and transactions are also not supported.
- This object is difficult to test since dependencies cannot easily be faked or substituted.

### Solution

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        // ds.setJdbcUrl(...); ds.setUsername(...); ds.setPassword(...);
        return ds;
    }
}

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {   // container injects the single managed bean
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

---

## Q6. JPA (entity)

### Issues

1. No `@Id`. Entities require a primary key. Otherwise Hibernate raises `AnnotationException` indicating that no identifier has been defined. Add `@Id` to `id`.
2. No semicolon following `private String email`, a syntax issue.
3. The `id` lacks `@GeneratedValue`. Manual assignment of the key is therefore required. Add `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
4. Missing imports for `jakarta.persistence.*` (`javax.persistence.*` for Spring Boot 2).
5. No getters and setters. Although field access still allows mapping to occur, these are required for Spring Data, JSON serialisation and general use.

### Solution

```java
import jakarta.persistence.*;

@Entity
@Table(name = "student")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "name", nullable = false)
    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}   // required no-arg constructor

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA (repository)

### Issues

1. Incorrectly using a class rather than an interface. Spring Data repositories must be interfaces and Spring then produces an implementation.
2. Extending a class. As `JpaRepository` is an interface, the repository must also be an interface that extends it.
3. Improperly defined generics. The generic type for `JpaRepository` should include both the entity and id types, for example `JpaRepository<Student, Long>`.
4. Query derivation does not correspond to the method name. `findByNameAndAge` requires two arguments (`name` and `age`) but only one is provided. This causes an application startup failure via either `PropertyReferenceException` or `IllegalArgumentException`. `Student` also needs an `age` property.
5. (Minor) `@Repository` is redundant for Spring Data interfaces as they are automatically recognised.

### Solution

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

`Student` must contain `private int age;` or `Integer age`.

---

## Q8. JDBC

### Issues

1. **Security: SQL injection.** String concatenation is used to construct a query. Consequently, if `city = "x' OR '1'='1"` is entered, all rows are returned. Malicious values can even be used to alter or remove data.
2. **Resource leakage.** Connections, statements and result sets are never closed. As a result, the connection pool and ultimately the database run out of connections under high demand.

### Solution 1: Basic JDBC with `PreparedStatement` and try-with-resources

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);                       // parameter is bound, not concatenated

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;                                    // everything closed automatically
}
```

### Solution 2: Spring's `JdbcTemplate`

```java
@Repository
public class UserDao {

    private final JdbcTemplate jdbcTemplate;

    public UserDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {
        return jdbcTemplate.queryForList(
            "SELECT name FROM users WHERE city = ?", String.class, city);
    }
}
```

`JdbcTemplate` executes a parameterised query (thereby avoiding SQL injection). It also manages opening and closing of the connection, statement and result set. Further, `SQLException`s are converted to unchecked `DataAccessException`s.

---

## Q9. REST API (controller)

### Issues

1. `@Controller` is used rather than `@RestController`. With `@Controller`, returned values are interpreted as view names. Invoking a method which returns a `User` therefore causes Spring to search for a `user` template and so either returns 404 or raises `TemplateInputException`. To return JSON values, `@RestController` must be employed (equivalent to `@Controller` + `@ResponseBody`).
2. No `@PathVariable` annotation for `getUser(Long id)`. The `{id}` path variable is not mapped to the method argument. Un-annotated simple data types are assumed to be optional `@RequestParam` values. So for `GET /api/users/5`, `id` is `null` and an error occurs when `findById(null)` is called.
3. No `@RequestBody` annotation for `create(User user)`. Model attribute binding from form and/or query parameters is performed by default. Thus the JSON body is not parsed and `User` is instantiated with all fields set to `null`/defaults.
4. (Improvement) `POST` should return a `201 Created` status. Likewise, a `404 Not Found` status should be returned for a non-existent user on `GET`.

### Solution

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API (semantics and error handling)

### Issues

1. **Improper use of `Optional`.** `repo.findById(id).get()` raises a `NoSuchElementException` if a product does not exist. This leads to a `500 Internal Server Error` status rather than the appropriate `404 Not Found`. Instead, a `ResponseEntity` can be returned, or `orElseThrow(...)` used.
2. **Incorrect HTTP method and URL.** A `@PostMapping("/delete/{id}")` is used for deletion. The URL contains a verb and `POST` is also inappropriate. REST dictates that `DELETE /api/products/{id}` should be used, as the HTTP method already indicates the operation to be carried out.
3. **Incorrect response and status codes.** `delete` returns a `"deleted"` string along with a `200 OK` status. Moreover, it does not verify whether a product exists. On successful deletion, `204 No Content` should be returned. If the product does not exist, `404 Not Found` should be given. (Injection via `@Autowired` is also not advised; prefer constructor injection.)

### Solution

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)                          // 200 OK
                   .orElse(ResponseEntity.notFound().build());       // 404 Not Found
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();                // 404 Not Found
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();                   // 204 No Content
    }
}
```

### Alternative solution for `get` using an exception

```java
return repo.findById(id)
           .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"));
```

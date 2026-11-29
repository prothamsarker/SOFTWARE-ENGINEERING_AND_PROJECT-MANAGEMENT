# CampusBoot – Mini Spring-Like Framework

## Project Information

| Field | Details |
|-------|---------|
| **Name** | Protham Sarker |
| **Student ID** | IT23027 |
| **Course Name** | Software Engineering and Project Management |
| **Project Title** | CampusBoot – Mini Spring-Like Framework |
| **Language** | Java |
| **JDK Version** | Java 21 |
| **External Libraries** | None |

---

## 1. Introduction

CampusBoot is a small Java project that demonstrates how some core ideas behind frameworks such as Spring can be implemented using Java Reflection and custom annotations.

The project creates a lightweight container that can discover component classes, instantiate them, and inject configuration values into fields. It also includes a simple validation mechanism that checks fields against configured ranges and a basic router that invokes methods mapped to URL-like paths.

The main purpose of CampusBoot is to understand how runtime annotations and Java Reflection can be used to build framework features without relying on external libraries.

---

## 2. Project Objectives

- Create custom runtime annotations: `@Component`, `@Value`, `@Range`, and `@Route`.
- Register component classes in a simple container.
- Inject configuration values into fields using reflection.
- Validate object fields against numeric ranges.
- Dispatch route paths to annotated methods.
- Demonstrate the framework with sample classes and a console-based `Main` program.

---

## 3. Technologies Used

- Java 21
- Java Reflection API
- Custom Java Annotations
- IntelliJ IDEA
- Java Collections Framework

No external libraries are required.

---

## 4. Project Structure

The four annotation files are in the `annotations` package, the three framework classes are in the `framework` package, and the starter classes are in the default package.

```text
CampusBoot/
├── README.md
└── src/
    ├── annotations/
    │   ├── Component.java
    │   ├── Value.java
    │   ├── Range.java
    │   └── Route.java
    │
    ├── framework/
    │   ├── Container.java
    │   ├── Validator.java
    │   └── Router.java
    │
    ├── GradeController.java
    ├── ReportPrinter.java
    ├── Student.java
    └── Main.java
```

---

## 5. Important Source Code

### 5.1 `annotations/Component.java`

Marks a class as a component that can be registered in the container. Its optional value specifies the bean name.

```java
package annotations;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface Component {
    String value() default "";
}
```

### 5.2 `annotations/Value.java`

Marks a field for configuration-value injection. The annotation value identifies the configuration key.

```java
package annotations;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Value {
    String value();
}
```

### 5.3 `annotations/Range.java`

Defines the allowed minimum and maximum values for a field, along with an optional validation message.

```java
package annotations;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Range {
    int min();
    int max();
    String message() default "Value out of range";
}
```

### 5.4 `annotations/Route.java`

Maps a method to a path that can be dispatched by the router.

```java
package annotations;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Route {
    String path();
}
```

### 5.5 `framework/Container.java`

The container scans supplied classes, creates instances of classes annotated with `@Component`, stores them by bean name, and injects configuration values into fields annotated with `@Value`.

```java
package framework;

import annotations.Component;
import annotations.Value;

import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.util.Collection;
import java.util.LinkedHashMap;
import java.util.Map;

public class Container {

    private final Map<String, Object> beans = new LinkedHashMap<>();

    public void scan(Class<?>... classes) {
        for (Class<?> clazz : classes) {
            if (clazz.isAnnotationPresent(Component.class)) {
                try {
                    Component component = clazz.getAnnotation(Component.class);
                    String beanName = component.value();

                    if (beanName.isEmpty()) {
                        beanName = Character.toLowerCase(clazz.getSimpleName().charAt(0))
                                + clazz.getSimpleName().substring(1);
                    }

                    Constructor<?> constructor = clazz.getDeclaredConstructor();
                    constructor.setAccessible(true);
                    Object instance = constructor.newInstance();
                    beans.put(beanName, instance);

                    System.out.println("[Container] Registered: "
                            + beanName + " (" + clazz.getSimpleName() + ")");
                } catch (Exception e) {
                    throw new RuntimeException(
                            "Could not register " + clazz.getSimpleName(), e);
                }
            } else {
                System.out.println("[Container] Skipped: "
                        + clazz.getSimpleName() + " (no @Component)");
            }
        }
    }

    public void injectValues(Map<String, String> config) {
        for (Object bean : beans.values()) {
            Class<?> clazz = bean.getClass();

            for (Field field : clazz.getDeclaredFields()) {
                if (field.isAnnotationPresent(Value.class)) {
                    try {
                        Value annotation = field.getAnnotation(Value.class);
                        String configKey = annotation.value();
                        String configValue = config.get(configKey);

                        if (configValue == null) {
                            throw new IllegalArgumentException(
                                    "Missing configuration key: " + configKey);
                        }

                        field.setAccessible(true);

                        if (field.getType() == String.class) {
                            field.set(bean, configValue);
                        } else if (field.getType() == int.class) {
                            field.setInt(bean, Integer.parseInt(configValue));
                        } else {
                            throw new IllegalArgumentException(
                                    "Unsupported field type: " + field.getType());
                        }

                        System.out.println("[Container] Injected: "
                                + configKey + " -> "
                                + clazz.getSimpleName() + "." + field.getName());
                    } catch (Exception e) {
                        throw new RuntimeException(
                                "Could not inject field: " + field.getName(), e);
                    }
                }
            }
        }
    }

    public Object getBean(String name) {
        return beans.get(name);
    }

    public Collection<Object> getBeans() {
        return beans.values();
    }
}
```

### 5.6 `framework/Validator.java`

Checks fields annotated with `@Range`. It returns a list of messages for values outside the allowed range.

```java
package framework;

import annotations.Range;

import java.lang.reflect.Field;
import java.util.ArrayList;
import java.util.List;

public class Validator {

    public static List<String> validate(Object obj) {
        List<String> errors = new ArrayList<>();
        Class<?> clazz = obj.getClass();

        for (Field field : clazz.getDeclaredFields()) {
            if (field.isAnnotationPresent(Range.class)) {
                try {
                    Range range = field.getAnnotation(Range.class);
                    field.setAccessible(true);

                    if (field.getType() != int.class) {
                        throw new IllegalArgumentException(
                                "@Range requires an int field: " + field.getName());
                    }

                    int actualValue = field.getInt(obj);

                    if (actualValue < range.min() || actualValue > range.max()) {
                        errors.add(field.getName()
                                + " - " + range.message()
                                + " (actual: " + actualValue + ")");
                    }
                } catch (IllegalAccessException e) {
                    throw new RuntimeException(
                            "Could not validate field: " + field.getName(), e);
                }
            }
        }

        return errors;
    }
}
```

### 5.7 `framework/Router.java`

Searches registered beans for a method annotated with `@Route` whose path matches the requested path. It invokes a matching no-argument method that returns a `String`, or returns a 404 message if no route matches.

```java
package framework;

import annotations.Route;

import java.lang.reflect.Method;

public class Router {

    public static String dispatch(Container c, String path) {
        for (Object bean : c.getBeans()) {
            Class<?> clazz = bean.getClass();

            for (Method method : clazz.getDeclaredMethods()) {
                if (method.isAnnotationPresent(Route.class)) {
                    Route route = method.getAnnotation(Route.class);

                    if (route.path().equals(path)
                            && method.getParameterCount() == 0
                            && method.getReturnType() == String.class) {
                        try {
                            method.setAccessible(true);
                            return (String) method.invoke(bean);
                        } catch (Exception e) {
                            throw new RuntimeException(
                                    "Could not execute route: " + path, e);
                        }
                    }
                }
            }
        }

        return "404 Not Found: " + path;
    }
}
```

### 5.8 `GradeController.java`

A component that receives configuration values and exposes two routes: `/hello` and `/status`.

```java
import annotations.Component;
import annotations.Value;
import annotations.Route;

@Component("gradeController")
public class GradeController {

    @Value("app.name")
    private String appName;

    @Value("app.passMark")
    private int passMark;

    @Route(path = "/hello")
    public String hello() {
        return "Welcome to " + appName;
    }

    @Route(path = "/status")
    public String status() {
        return "Pass mark is " + passMark;
    }
}
```

### 5.9 `ReportPrinter.java`

This class intentionally has no `@Component` annotation. It demonstrates that the container skips classes that are not marked as components.

```java
public class ReportPrinter {

}
```

### 5.10 `Student.java`

Defines a student with a score and semester. Both fields are validated using `@Range`.

```java
import annotations.Range;

public class Student {

    @Range(
        min = 0,
        max = 100,
        message = "Score must be between 0 and 100"
    )
    private int score;

    @Range(min = 1, max = 12)
    private int semester;

    public Student(int score, int semester) {
        this.score = score;
        this.semester = semester;
    }
}
```

### 5.11 `Main.java`

The entry point of the application. It configures the container, registers classes, injects values, validates sample students, and dispatches sample routes.

```java
import framework.Container;
import framework.Validator;
import framework.Router;

import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Main {

    public static void main(String[] args) {

        Map<String, String> config = new HashMap<>();

        config.put("app.name", "CampusBoot");
        config.put("app.passMark", "40");

        Container container = new Container();

        container.scan(
                GradeController.class,
                ReportPrinter.class
        );

        container.injectValues(config);

        System.out.println("--- Validation ---");

        for (Student s : List.of(
                new Student(120, 5),
                new Student(85, 5),
                new Student(70, 15)
        )) {

            List<String> errors = Validator.validate(s);

            if (errors.isEmpty()) {
                System.out.println("OK");
            } else {
                errors.forEach(e ->
                        System.out.println("VIOLATION: " + e));
            }
        }

        System.out.println("--- Routing ---");

        for (String p : new String[]{
                "/hello",
                "/status",
                "/unknown"
        }) {

            System.out.println(
                    "[Router] " + p + " -> "
                            + Router.dispatch(container, p)
            );
        }
    }
}
```

---

## 6. How to Run the Project

1. Open the `CampusBoot` project in IntelliJ IDEA.
2. Make sure the project is configured to use **JDK 21**.
3. Open `src/Main.java`.
4. Click the green **Run** icon beside the `main` method, or right-click the file and choose **Run 'Main.main()'**.
5. View the output in IntelliJ IDEA's **Run** window.

---

## 7. Expected Output

```text
[Container] Registered: gradeController (GradeController)
[Container] Skipped: ReportPrinter (no @Component)
[Container] Injected: app.name -> GradeController.appName
[Container] Injected: app.passMark -> GradeController.passMark
--- Validation ---
VIOLATION: score - Score must be between 0 and 100 (actual: 120)
OK
VIOLATION: semester - Value out of range (actual: 15)
--- Routing ---
[Router] /hello -> Welcome to CampusBoot
[Router] /status -> Pass mark is 40
[Router] /unknown -> 404 Not Found: /unknown
```

A successful run ends with:

```text
Process finished with exit code 0
```

---

## 8. Key Concepts Demonstrated

| Concept | Description |
|---------|-------------|
| **Runtime annotations** | `@Retention(RetentionPolicy.RUNTIME)` makes the annotations available to Java Reflection while the application is running. |
| **Reflection** | The framework inspects classes, constructors, fields, and methods at runtime. |
| **Component registration** | `@Component` identifies classes that should be created and stored by the container. |
| **Configuration injection** | `@Value` maps configuration keys to object fields. |
| **Validation** | `@Range` defines numeric limits and the validator reports violations. |
| **Method routing** | `@Route` associates a path with a method that the router can invoke. |

---

## 9. Conclusion

CampusBoot demonstrates how a basic framework can be developed using core Java features. Through custom annotations and Reflection, the project implements simple component registration, configuration injection, field validation, and method routing.

Although it is much smaller than Spring, it provides a practical introduction to the mechanisms that frameworks use to reduce repetitive application code and organize program behavior.

---

**Submitted by:** Protham Sarker
**Student ID:** IT23027
**Course:** Software Engineering and Project Management

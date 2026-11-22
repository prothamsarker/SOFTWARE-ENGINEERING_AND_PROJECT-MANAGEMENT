# Spring Boot: Hello World Web Application

### Course: Software Engineering and Project Management
**Practical Lab Assignment — Spring Boot REST Controller & Web Architecture**

---

## Student Information

| Field | Details |
|---|---|
| **Student Name** | Protham Sarker |
| **Student ID** | IT23027 |
| **Course** | Software Engineering and Project Management |
| **Assignment** | Spring Boot Hello World Web Application |
| **Framework / Language** | Spring Boot 4.2.0 / Java 21 (LTS) |
| **Build System** | Apache Maven (Maven Wrapper Included) |
| **GitHub Directory** | [HelloWorldSprintBoot](https://github.com/prothamsarker/SOFTWARE-ENGINEERING_AND_PROJECT-MANAGEMENT/tree/main/ASSIGNMENTS/HelloWorldSprintBoot) |

---

## 01 Project Overview & Objectives

This project is a modern, enterprise-ready Spring Boot web application that exposes a RESTful web service endpoint returning a greeting message. It demonstrates the foundational concepts of Spring Boot's opinionated defaults, auto-configuration, embedded servlet containers, and Spring Web MVC architecture.

### Key Objectives
- **Spring Boot Ecosystem**: Initialize and configure a lightweight web application leveraging Spring Boot's starter dependencies (`spring-boot-starter-webmvc`).
- **RESTful Controller**: Implement an HTTP GET mapping using `@RestController` and `@GetMapping` to handle requests at the root context path (`/`).
- **Embedded Container Integration**: Deploy and run seamlessly on an embedded Apache Tomcat 11 web server on port `8080` without requiring external servlet container configurations.
- **Automated Testing & Build Automation**: Validate application context initialization through Spring Boot Test (`@SpringBootTest`) and build an executable fat JAR with the Spring Boot Maven Plugin.

---

## 02 System & Build Architecture

### 2.1 Request & Runtime Architecture
The following sequence illustrates the complete request-response flow when a client connects to the service:

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client / Browser / cURL
    participant Tomcat as Embedded Tomcat Server [Port 8080]
    participant Dispatcher as DispatcherServlet
    participant Handler as HandlerMapping
    participant Controller as HelloWorldController
    
    Client->>Tomcat: HTTP GET /
    Tomcat->>Dispatcher: Forward HttpServletRequest
    Dispatcher->>Handler: Resolve Handler for URI "/"
    Handler-->>Dispatcher: Return HelloWorldController.hello()
    Dispatcher->>Controller: Invoke hello()
    Controller-->>Dispatcher: Return "Hello World"
    Dispatcher-->>Tomcat: HTTP 200 OK with text/plain body
    Tomcat-->>Client: HTTP/1.1 200 OK ("Hello World")
```

### 2.2 Component Architecture Diagram

![Component Architecture](screenshots/architecture_diagram.png)

```mermaid
flowchart TD
    subgraph ClientTier ["Client Tier"]
        Browser["Web Browser (HTTP Client)"]
        Curl["cURL / Postman / CLI"]
    end

    subgraph Container ["Spring Boot Application Container - Port 8080"]
        subgraph WebServer ["Embedded Web Server"]
            Tomcat["Apache Tomcat 11.0.x"]
        end

        subgraph Framework ["Spring Web MVC Framework"]
            DS["DispatcherServlet (Front Controller)"]
            HM["HandlerMapping / RequestMappingHandler"]
            HMC["HttpMessageConverter"]
        end

        subgraph AppLogic ["Application Business Logic"]
            Controller["HelloWorldController<br/>@RestController<br/>@GetMapping('/')"]
            App["HelloworldApplication<br/>@SpringBootApplication"]
        end
    end

    Browser -->|HTTP GET /| Tomcat
    Curl -->|HTTP GET /| Tomcat
    Tomcat --> DS
    DS --> HM
    HM --> Controller
    Controller -->|Return 'Hello World'| HMC
    HMC --> DS
    DS --> Tomcat
    Tomcat -->|HTTP 200 Response| Browser
```

### 2.3 Maven Build Lifecycle Architecture
The build and packaging workflow handles dependency resolution, class compilation, unit testing, and packaging:

| Phase | Maven Goal / Plugin | Function |
|---|---|---|
| **Validate** | `maven-resources-plugin:resources` | Copies and processes configuration files (`application.properties`). |
| **Compile** | `maven-compiler-plugin:compile` | Compiles Java source files with `javac` targeting Java 21 bytecode. |
| **Test-Compile** | `maven-compiler-plugin:testCompile` | Compiles test classes (`HelloworldApplicationTests.java`). |
| **Test** | `maven-surefire-plugin:test` | Executes JUnit 5 integration tests to verify application context loads. |
| **Package** | `maven-jar-plugin:jar` | Packages compiled classes into standard JAR. |
| **Repackage** | `spring-boot-maven-plugin:repackage` | Repackages the archive into a self-contained executable fat JAR with embedded Tomcat dependencies. |

---

## 03 Technologies & Requirements

| Category | Technology / Specification | Version |
|---|---|---|
| **Java Development Kit** | OpenJDK / Eclipse Temurin | 21 (LTS) |
| **Framework** | Spring Boot | 4.2.0 |
| **Web Layer** | Spring Web MVC Starter | 4.2.0 |
| **Embedded Server** | Apache Tomcat | 11.0.x |
| **Build Tool** | Apache Maven | 3.9+ (Wrapper Included) |
| **Testing** | Spring Boot Starter Test / JUnit Platform | 6.x |
| **Operating System** | Windows 11 Pro / x64 | 23H2+ |

---

## 04 Project Structure

```text
HelloWorldSprintBoot/
├── .mvn/
│   └── wrapper/
│       └── maven-wrapper.properties
├── screenshots/
│   ├── browser_interface.png        # Web browser endpoint verification
│   ├── spring_boot_startup.png      # Application startup and curl execution log
│   └── maven_test_success.png       # Maven build & integration test verification
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── helloworld/
│   │   │               ├── HelloworldApplication.java      # Main entry point
│   │   │               └── HelloWorldController.java       # REST controller
│   │   └── resources/
│   │       ├── static/                                     # Static web assets
│   │       ├── templates/                                  # View templates
│   │       └── application.properties                      # App properties
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── helloworld/
│                       └── HelloworldApplicationTests.java # Context load test
├── .gitattributes
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml                                                 # Maven configuration
└── README.md                                               # Documentation
```

---

## 05 Key Code Artifacts

### 1. REST Controller (`HelloWorldController.java`)
The REST controller provides the root endpoint (`/`). The `@RestController` annotation combines `@Controller` and `@ResponseBody`, instructing Spring to write the return string directly to the HTTP response body.

```java
package com.example.helloworld;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

/**
 * Controller to expose RESTful endpoints for the Hello World service.
 */
@RestController
public class HelloWorldController {

    /**
     * Handles HTTP GET requests to the root path.
     * 
     * @return Greeting message string
     */
    @GetMapping("/")
    public String hello() {
        return "Hello World";
    }
}
```

### 2. Application Entry Point (`HelloworldApplication.java`)
Bootstraps the Spring Application context, triggers component scanning, and launches the embedded Tomcat container.

```java
package com.example.helloworld;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * Main application class responsible for bootstrapping the Spring Boot context.
 */
@SpringBootApplication
public class HelloworldApplication {

    public static void main(String[] args) {
        SpringApplication.run(HelloworldApplication.class, args);
    }
}
```

### 3. Application Integration Test (`HelloworldApplicationTests.java`)
Verifies that the Spring Boot application context loads without errors.

```java
package com.example.helloworld;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class HelloworldApplicationTests {

    @Test
    void contextLoads() {
        // Confirms that the Spring context initializes properly
    }
}
```

### 4. Maven Dependency Descriptor (`pom.xml`)
Declares `spring-boot-starter-parent` for dependency version management, `spring-boot-starter-webmvc` for web capabilities, and the `spring-boot-maven-plugin` for packaging.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>4.2.0</version>
		<relativePath/>
	</parent>
	<groupId>com.example</groupId>
	<artifactId>helloworld</artifactId>
	<version>0.0.1-SNAPSHOT</version>

	<properties>
		<java.version>21</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
</project>
```

---

## 06 How to Build, Run & Test

### 1. Run via Maven Wrapper
Execute directly from the command prompt or terminal:
```bash
# Windows (CMD / PowerShell)
.\mvnw.cmd spring-boot:run

# Linux / macOS
./mvnw spring-boot:run
```

### 2. Package into Executable JAR & Run
```bash
# Build the repackaged fat JAR (skipping tests if needed)
.\mvnw.cmd clean package -DskipTests

# Run the standalone JAR with Java 21
java -jar target/helloworld-0.0.1-SNAPSHOT.jar
```

### 3. Run Automated Tests
```bash
.\mvnw.cmd test
```

### 4. Test the Endpoint
Once the server is running on `http://localhost:8080`:
```bash
# Using cURL
curl http://localhost:8080/

# Or open in browser:
# http://localhost:8080/
```

---

## 07 Interface & Working Project Screenshots

### 7.1 Web Browser Interface
The endpoint `http://localhost:8080/` successfully serves the `Hello World` response from the Spring Boot REST controller:

![Browser Interface](screenshots/browser_interface.png)

---

### 7.2 Application Execution & cURL Verification
Spring Boot boots up in ~6 seconds on embedded Tomcat 11, followed by verification using cURL:

![Application Execution](screenshots/spring_boot_startup.png)

---

### 7.3 Maven Integration Tests & Build Success
Maven Surefire executes the test suite with 0 failures and 0 errors, resulting in `BUILD SUCCESS`:

![Maven Test Success](screenshots/maven_test_success.png)

---

## 08 Conclusion

This project successfully proves the core principles of Spring Boot development:
1. Rapid development with zero-XML configuration.
2. Production-grade embedded web server integration.
3. Clean separation of concerns through MVC annotations.
4. Comprehensive testing and self-contained deployment packaging.

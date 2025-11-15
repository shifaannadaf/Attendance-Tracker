# Attendance Tracker

This repository is an Employee Attendance Tracker (Java / Maven multi-module project).

Modules
- `eureka-server` - service discovery (Eureka)
- `employee-service` - employee microservice (persistence + APIs)

Prerequisites
- Java 21 (OpenJDK 21)
- Maven 3.8+
- Git

Quick build & run (development)
1. Build the whole project:

```bash
mvn clean package
```

2. Run Eureka server (after fixes; port 8761):

```bash
mvn -f eureka-server/pom.xml spring-boot:run
# or
java -jar eureka-server/target/*.jar
```

3. Run employee-service (convert to Spring Boot app if necessary):

```bash
mvn -f employee-service/pom.xml spring-boot:run
# or
java -jar employee-service/target/*.jar
```

Known issues / next tasks
- `eureka-server/src/main/java/com/tracker/Main.java` currently references a different class name in `SpringApplication.run(...)` — fix required.
- `employee-service` currently contains a console-style `Main` class and is not annotated as a Spring Boot application; convert to `@SpringBootApplication` and add `spring-boot-maven-plugin`.
- Parent `pom.xml` should declare a Spring Boot parent or import the Spring Boot BOM to lock versions (recommended).

Contributing
- Create issues for features/bugs.
- Make small PRs; include tests where possible.

Contact
- Repository remote: https://github.com/shifaannadaf/Attendance-Tracker.git


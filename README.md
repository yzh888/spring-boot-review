# Spring Boot Review

A multi-module Maven project I used to review Spring Boot 2.2 topic by topic. Each module is a small runnable app focused on one area; some modules have their own notes in a module README.

| Module | Topic |
|---|---|
| [`spring-boot-start`](spring-boot-start) | First REST controllers with Spring Web |
| [`spring-boot-application`](spring-boot-application) | How `SpringApplication` starts: custom `ApplicationContextInitializer`, `ApplicationListener` and `SpringApplicationRunListener` registered through `META-INF/spring.factories` ([notes](spring-boot-application/README.md)) |
| [`spring-boot-configuration`](spring-boot-configuration) | Custom banner, `@ConfigurationProperties`, dev/test/prod profiles, Tomcat settings and HTTPS with a keystore plus an HTTP connector ([notes](spring-boot-configuration/README.md)) |
| [`spring-boot-jpa`](spring-boot-jpa) | Spring Data JPA with entity relations (class, course, student, teacher), and two data sources (primary and secondary) |
| [`spring-boot-task-schedule`](spring-boot-task-schedule) | `@Scheduled` tasks, multithreaded scheduling, `@Async` tasks, cron expressions stored in the database, Quartz jobs, sending mail |
| [`spring-boot-quartz`](spring-boot-quartz) | Dynamic Quartz jobs stored in the database that can be started, stopped and rescheduled over HTTP, Shiro, and separate internal/external ports with a filter that restricts internal endpoints (tables in `quartz_innodb.sql` and `job_entity.sql`) |

## Tech Stack

Spring Boot 2.2, Spring Web, Spring Data JPA, MySQL, HikariCP, Quartz, Spring Mail, Apache Shiro, Hutool, Lombok, JUnit 5

## Running a Module

Each module is its own Spring Boot app:

```bash
cd spring-boot-jpa
./mvnw spring-boot:run
```

Modules that use a database (`spring-boot-jpa`, `spring-boot-task-schedule`, `spring-boot-quartz`) need a MySQL database configured in their `application.properties` / `application.yml` first.

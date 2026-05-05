# Spring Boot Architecture Demo

## Architecture
Typical layered architecture:
```
Controller (HTTP) -> Service -> Repository (JPA/H2) -> DB
```

@SpringBootApplication enables:
- @Configuration
- @EnableAutoConfiguration  
- @ComponentScan

Run: mvn spring-boot:run

Endpoints: /api/items (CRUD)

**Basic full stack demo showing Spring Boot architecture.**

# Bank Account Microservice (`bank-account-service`)

> **Author:** **HYNDI ELMEHDI**  
> **Project:** TP 1 — Microservices Implementation (`tp1-microservices-impl`)

A Spring Boot (`2.7.3`) microservice implementing bank account management with a clean layered architecture: custom REST API (`/api/bankAccounts`), Spring Data REST with HAL+JSON & Projections (`/bankAccounts`), DTOs, Service & Mapper layers, H2 in-memory database, Swagger / OpenAPI UI, and GraphQL readiness.

---

## Tech Stack

| Category | Technology |
| --- | --- |
| **Language** | Java 17 |
| **Framework** | Spring Boot `2.7.3` |
| **Build Tool** | Apache Maven |
| **Web / REST** | Spring Web, Spring Data REST |
| **Persistence** | Spring Data JPA, Hibernate, H2 In-Memory Database |
| **API Documentation** | SpringDoc OpenAPI / Swagger UI (`1.7.0`) |
| **GraphQL (Ready)** | Spring for GraphQL + GraphiQL |
| **Productivity** | Project Lombok, Spring Boot DevTools |

---

## Architecture

The service follows a layered Spring Boot microservice architecture separating HTTP transport, business logic, DTO mapping, and persistence:

```mermaid
flowchart LR
    Client["REST / Swagger / Postman Client"]

    subgraph Web["Web & API Layer"]
        Ctrl["AccountRestController (/api/bankAccounts)"]
        SDR["Spring Data REST (/bankAccounts & Projections)"]
    end

    subgraph Business["Service & Mapping Layer"]
        Svc["AccountService / AccountServiceImpl"]
        Map["AccountMapper (BeanUtils)"]
        DTO["BankAccountRequestDTO / BankAccountResponseDTO"]
    end

    subgraph Data["Persistence Layer"]
        Repo["BankAccountRepository (JpaRepository)"]
        Proj["AccountProjection (p1)"]
        Entity["BankAccount & AccountType"]
        DB[("H2 Database (jdbc:h2:mem:account-db)")]
    end

    Client --> Ctrl
    Client --> SDR
    Ctrl --> Svc
    Ctrl --> Repo
    Svc --> Map
    Svc --> DTO
    Svc --> Repo
    SDR --> Repo
    SDR --> Proj
    Repo --> Entity
    Repo --> DB
```

---

## Project Structure

```text
tp-1-microsrervices-impl/
├── bank-account-service/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/org/sid/bankaccountservice/
│       │   │   ├── BankAccountServiceApplication.java   # Main app + CommandLineRunner data seeder
│       │   │   ├── dto/
│       │   │   │   ├── BankAccountRequestDTO.java       # Incoming create payload
│       │   │   │   └── BankAccountResponseDTO.java      # Outgoing account response
│       │   │   ├── entities/
│       │   │   │   ├── BankAccount.java                 # JPA Entity
│       │   │   │   └── AccountProjection.java           # Spring Data REST projection (p1)
│       │   │   ├── enums/
│       │   │   │   └── AccountType.java                 # CURRENT_ACCOUNT, SAVING_ACCOUNT
│       │   │   ├── mappers/
│       │   │   │   └── AccountMapper.java               # Entity <-> DTO mapper
│       │   │   ├── repositories/
│       │   │   │   └── BankAccountRepository.java       # JPA + @RepositoryRestResource + /byType
│       │   │   ├── service/
│       │   │   │   ├── AccountService.java              # Service contract
│       │   │   │   └── AccountServiceImpl.java          # Transactional business logic
│       │   │   └── web/
│       │   │       └── AccountRestController.java       # Custom REST endpoints (/api)
│       │   └── resources/
│       │       └── application.properties               # Port 8081, H2, JPA, GraphiQL, ANSI logs
│       └── test/
│           └── java/org/sid/bankaccountservice/
│               └── BankAccountServiceApplicationTests.java
├── postman/
│   └── bank-account-service.postman_collection.json     # Postman v2.1 CRUD test suite
├── snapshots/                                           # Visual verification screenshots
└── README.md
```

---

## Development Workflow

1. **Project Bootstrap & Configuration:** Initialized Maven Spring Boot `2.7.3` (Java 17) project on port `8081` with H2 in-memory database (`jdbc:h2:mem:account-db`), H2 console, JPA DDL auto-update, GraphiQL, and ANSI-colored console logs (blue, red, yellow).
2. **Domain Model & Persistence:** Created `AccountType` enum, `BankAccount` JPA entity, and `BankAccountRepository` extending `JpaRepository<BankAccount, String>`.
3. **Startup Data Seeding:** Added a `@Bean CommandLineRunner` in `BankAccountServiceApplication` to populate 10 random `BankAccount` records (`MAD` currency, random balance and `AccountType`) on startup.
4. **Custom REST Controller:** Implemented full CRUD (`GET`, `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}`) in `AccountRestController` and validated all cases with Postman.
5. **OpenAPI / Swagger Documentation:** Added `springdoc-openapi-ui` (`1.7.0`) for interactive API exploration and testing.
6. **Spring Data REST & Projections:** Added `spring-boot-starter-data-rest`, annotated `BankAccountRepository` with `@RepositoryRestResource`, prefixed `AccountRestController` with `@RequestMapping("/api")` to avoid route collisions, added `AccountProjection` (`p1`), and customized the search endpoint via `@RestResource(path = "/byType")` and `@Param("t")`.
7. **DTO, Service & Mapper Layers:** Introduced `BankAccountRequestDTO`, `BankAccountResponseDTO`, `AccountService` / `AccountServiceImpl`, and `AccountMapper` (using `BeanUtils.copyProperties`), and refactored `POST /api/bankAccounts` to delegate through the service layer.

---

## Endpoints & Tools Reference

| Resource | URL |
| --- | --- |
| **Custom REST — All Accounts** | `GET http://localhost:8081/api/bankAccounts` |
| **Custom REST — Account by ID** | `GET http://localhost:8081/api/bankAccounts/{id}` |
| **Custom REST — Create Account (DTO)** | `POST http://localhost:8081/api/bankAccounts` |
| **Custom REST — Update Account** | `PUT http://localhost:8081/api/bankAccounts/{id}` |
| **Custom REST — Delete Account** | `DELETE http://localhost:8081/api/bankAccounts/{id}` |
| **Spring Data REST (HAL+JSON)** | `GET http://localhost:8081/bankAccounts` |
| **Spring Data REST — Projection `p1`** | `GET http://localhost:8081/bankAccounts?projection=p1` |
| **Spring Data REST — Search by Type** | `GET http://localhost:8081/bankAccounts/search/byType?t=SAVING_ACCOUNT` |
| **Swagger UI** | `http://localhost:8081/swagger-ui.html` |
| **OpenAPI JSON** | `http://localhost:8081/v3/api-docs` |
| **H2 Console** | `http://localhost:8081/h2-console` (`JDBC URL`: `jdbc:h2:mem:account-db`, `User`: `sa`, `Password`: *empty*) |

---

## Running the Project

```bash
cd bank-account-service
mvn clean test
mvn spring-boot:run
```

---

## Remark Concerning the Postman Collection

> **Note:** The Postman collection at [`postman/bank-account-service.postman_collection.json`](postman/bank-account-service.postman_collection.json) was created and executed **before** introducing Spring Data REST (`@RepositoryRestResource`), `@RequestMapping("/api")` on `AccountRestController`, and `BankAccountRequestDTO`.
>
> - Its requests currently target `{{baseUrl}}/bankAccounts`, which now resolves to **Spring Data REST** (HAL+JSON) rather than the custom controller.
> - To test the custom controller endpoints with the collection, prefix paths with `/api/bankAccounts` (or set `baseUrl` to `http://localhost:8081/api`), and note that `POST /api/bankAccounts` now accepts `BankAccountRequestDTO` (`balance`, `currency`, `type`) and always auto-generates the UUID in `AccountServiceImpl`.

---

## Snapshots

### 1. H2 Console & Initial REST Response

#### H2 Database Console (`SELECT * FROM BANK_ACCOUNT`)
![H2 Console Bank Account](snapshots/h2-console-bank-account.png)

#### Custom REST Controller (`GET /bankAccounts`)
![GET Bank Accounts REST](snapshots/get-bank-accounts-rest.png)

---

### 2. Swagger UI & Spring Data REST

#### Swagger UI (`GET /bankAccounts/{id}`)
![Swagger UI](snapshots/swagger-ui-get-bank-account.png)

#### Spring Data REST HAL+JSON Response (`/bankAccounts`)
![Spring Data REST](snapshots/spring-data-rest-bank-accounts.png)

---

### 3. Postman CRUD Test Suite

| # | Test Case | Screenshot |
| --- | --- | --- |
| 1 | `GET` All Bank Accounts | ![01 GET All](snapshots/postman/01-get-all-bank-accounts.png) |
| 2 | `POST` Create Bank Account (Auto UUID) | ![02 POST Auto UUID](snapshots/postman/02-post-create-auto-uuid.png) |
| 3 | `POST` Create Bank Account (Custom ID) | ![03 POST Custom ID](snapshots/postman/03-post-create-custom-id.png) |
| 4 | `GET` Bank Account by Auto UUID | ![04 GET Auto UUID](snapshots/postman/04-get-by-auto-uuid.png) |
| 5 | `GET` Bank Account by Custom ID | ![05 GET Custom ID](snapshots/postman/05-get-by-custom-id.png) |
| 6 | `PUT` Update Bank Account | ![06 PUT Update](snapshots/postman/06-put-update-bank-account.png) |
| 7 | `DELETE` Bank Account (Auto UUID) | ![07 DELETE Auto UUID](snapshots/postman/07-delete-auto-uuid.png) |
| 8 | `DELETE` Bank Account (Custom ID) | ![08 DELETE Custom ID](snapshots/postman/08-delete-custom-id.png) |
| 9 | `GET` Non-Existent Bank Account (Error Case) | ![09 GET Error Case](snapshots/postman/09-get-not-found-error.png) |

---

*Maintained by **HYNDI ELMEHDI**.*

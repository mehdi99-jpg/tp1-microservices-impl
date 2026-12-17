# Bank Account Microservice (`bank-account-service`)

> **Author:** **HYNDI ELMEHDI**  
> **Project:** TP 1 — Microservices Implementation (`tp1-microservices-impl`)

A Spring Boot (`3.5.0`) microservice implementing bank account and customer management with a clean layered architecture: custom REST API (`/api/bankAccounts`), Spring Data REST with HAL+JSON & Projections (`/bankAccounts`), GraphQL API with Queries, Mutations, Variables & Custom Exception Handling (`/graphql` + `/graphiql`), DTOs, Service & Mapper layers, H2 in-memory database, and Swagger / OpenAPI UI.

---

## Tech Stack

| Category | Technology |
| --- | --- |
| **Language** | Java 17 |
| **Framework** | Spring Boot `3.5.0` *(upgraded from `2.7.3` for native GraphiQL 4 support & `jakarta.persistence`)* |
| **Build Tool** | Apache Maven |
| **Web / REST** | Spring Web, Spring Data REST |
| **GraphQL** | Spring for GraphQL (`1.4.0`), GraphiQL 4 |
| **Persistence** | Spring Data JPA, Hibernate 6, H2 In-Memory Database |
| **API Documentation** | SpringDoc OpenAPI / Swagger UI (`2.8.8`) |
| **Productivity** | Project Lombok, Spring Boot DevTools |

---

## Architecture

The service follows a layered Spring Boot microservice architecture separating HTTP/GraphQL transport, exception handling, business logic, DTO mapping, and persistence:

```mermaid
flowchart LR
    Client["REST / Swagger / Postman / GraphiQL Client"]

    subgraph Web["Web & API Layer"]
        Ctrl["AccountRestController (/api/bankAccounts)"]
        GQL["BankAccountGraphQLController (/graphql)"]
        Ex["CustomDataFetcherExceptionResolver"]
        SDR["Spring Data REST (/bankAccounts & Projections)"]
    end

    subgraph Business["Service & Mapping Layer"]
        Svc["AccountService / AccountServiceImpl"]
        Map["AccountMapper (BeanUtils)"]
        DTO["BankAccountRequestDTO / BankAccountResponseDTO"]
    end

    subgraph Data["Persistence Layer"]
        Repo["BankAccountRepository (JpaRepository)"]
        CustRepo["CustomerRepository (JpaRepository)"]
        Proj["AccountProjection (p1)"]
        Entity["BankAccount & Customer & AccountType"]
        DB[("H2 Database (jdbc:h2:mem:account-db)")]
    end

    Client --> Ctrl
    Client --> GQL
    Client --> SDR
    GQL --> Ex
    GQL --> Svc
    GQL --> Repo
    GQL --> CustRepo
    Ctrl --> Svc
    Ctrl --> Repo
    Svc --> Map
    Svc --> DTO
    Svc --> Repo
    SDR --> Repo
    SDR --> Proj
    Repo --> Entity
    CustRepo --> Entity
    Repo --> DB
    CustRepo --> DB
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
│       │   │   ├── BankAccountServiceApplication.java          # Main app + CommandLineRunner data seeder
│       │   │   ├── dto/
│       │   │   │   ├── BankAccountRequestDTO.java              # Incoming create/update payload
│       │   │   │   └── BankAccountResponseDTO.java             # Outgoing account response
│       │   │   ├── entities/
│       │   │   │   ├── BankAccount.java                        # JPA Entity (@ManyToOne Customer)
│       │   │   │   ├── Customer.java                           # JPA Entity (@OneToMany BankAccount)
│       │   │   │   └── AccountProjection.java                  # Spring Data REST projection (p1)
│       │   │   ├── enums/
│       │   │   │   └── AccountType.java                        # CURRENT_ACCOUNT, SAVING_ACCOUNT
│       │   │   ├── exceptions/
│       │   │   │   └── CustomDataFetcherExceptionResolver.java # Custom GraphQL error resolver
│       │   │   ├── mappers/
│       │   │   │   └── AccountMapper.java                      # Entity <-> DTO mapper
│       │   │   ├── repositories/
│       │   │   │   ├── BankAccountRepository.java              # JPA + @RepositoryRestResource + /byType
│       │   │   │   └── CustomerRepository.java                 # JPA repository for Customer
│       │   │   ├── service/
│       │   │   │   ├── AccountService.java                     # Service contract (addAccount, updateAccount)
│       │   │   │   └── AccountServiceImpl.java                 # Transactional business logic
│       │   │   └── web/
│       │   │       ├── AccountRestController.java              # Custom REST endpoints (/api)
│       │   │       └── BankAccountGraphQLController.java       # GraphQL Queries & Mutations
│       │   └── resources/
│       │       ├── application.properties                      # Port 8081, H2, JPA, GraphiQL, ANSI logs
│       │       └── graphql/
│       │           └── schema.graphqls                         # GraphQL SDL schema
│       └── test/
│           └── java/org/sid/bankaccountservice/
│               └── BankAccountServiceApplicationTests.java
├── postman/
│   └── bank-account-service.postman_collection.json            # Postman v2.1 CRUD test suite
├── snapshots/
│   ├── postman/                                                # Postman REST CRUD screenshots (01–09)
│   └── graphql/                                                # GraphiQL Query/Mutation screenshots (01–11)
└── README.md
```

---

## Development Workflow

1. **Project Bootstrap & Configuration:** Initialized Maven Spring Boot project (Java 17) on port `8081` with H2 in-memory database (`jdbc:h2:mem:account-db`), H2 console, JPA DDL auto-update, GraphiQL, and ANSI-colored console logs (blue, red, yellow).
2. **Domain Model & Persistence:** Created `AccountType` enum, `BankAccount` JPA entity, and `BankAccountRepository` extending `JpaRepository<BankAccount, String>`.
3. **Startup Data Seeding:** Added a `@Bean CommandLineRunner` in `BankAccountServiceApplication` to seed customers (`Mehdi`, `Zineb`, `Hamza`, `Ayman`, `Younes`, `Radouane`, `Khadija`) and 10 random `BankAccount` records per customer.
4. **Custom REST Controller:** Implemented full CRUD (`GET`, `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}`) in `AccountRestController` and validated all cases with Postman.
5. **OpenAPI / Swagger Documentation:** Added SpringDoc OpenAPI UI for interactive REST API exploration and testing.
6. **Spring Data REST & Projections:** Added `spring-boot-starter-data-rest`, annotated `BankAccountRepository` with `@RepositoryRestResource`, prefixed `AccountRestController` with `@RequestMapping("/api")` to avoid route collisions, added `AccountProjection` (`p1`), and customized the search endpoint via `@RestResource(path = "/byType")` and `@Param("t")`.
7. **DTO, Service & Mapper Layers:** Introduced `BankAccountRequestDTO`, `BankAccountResponseDTO`, `AccountService` / `AccountServiceImpl`, and `AccountMapper` (using `BeanUtils.copyProperties`), and refactored `POST /api/bankAccounts` to delegate through the service layer.
8. **Spring Boot 3.5.0 Upgrade:** Upgraded from Spring Boot `2.7.3` to `3.5.0` (migrating `javax.persistence` → `jakarta.persistence` and `springdoc-openapi-starter-webmvc-ui 2.8.8`) so the built-in GraphiQL UI uses pinned `esm.sh` GraphiQL 4 assets without requiring any custom HTML override.
9. **GraphQL API & Custom Exception Handling:** Defined `schema.graphqls` and `BankAccountGraphQLController` with queries (`accountsList`, `bankAccountById`, `customers`) and mutations (`addAccount`, `updateAccount`, `deleteAccount`), plus `CustomDataFetcherExceptionResolver` for clean GraphQL error messages.
10. **Customer Entity & Bidirectional Relationship:** Added `Customer` (`@OneToMany(mappedBy = "customer")` with `@JsonProperty(access = JsonProperty.Access.WRITE_ONLY)` to prevent REST JSON recursion) and `@ManyToOne Customer` on `BankAccount`, exposed seamlessly in GraphQL.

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
| **GraphQL Endpoint** | `POST http://localhost:8081/graphql` |
| **GraphiQL Playground** | `http://localhost:8081/graphiql` |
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

### 4. GraphQL API & GraphiQL Test Suite

| # | GraphQL Operation | Screenshot |
| --- | --- | --- |
| 1 | `query { accountsList }` (All Fields) | ![01 GraphiQL Accounts List](snapshots/graphql/01-graphiql-accounts-list-all-fields.png) |
| 2 | `query { accountsList }` (Selected Fields Projection) | ![02 GraphiQL Projection](snapshots/graphql/02-graphiql-accounts-list-projection.png) |
| 3 | `query { bankAccountById }` | ![03 GraphiQL Account By ID](snapshots/graphql/03-graphiql-bank-account-by-id.png) |
| 4 | `query { bankAccountById }` (Default `INTERNAL_ERROR` Before Resolver) | ![04 GraphiQL Default Error](snapshots/graphql/04-graphiql-bank-account-not-found-error.png) |
| 5 | `query { bankAccountById }` (Custom Exception Handling) | ![05 GraphiQL Custom Exception](snapshots/graphql/05-graphiql-custom-exception-handling.png) |
| 6 | `mutation { addAccount }` | ![06 GraphiQL Add Account](snapshots/graphql/06-graphiql-add-account-mutation.png) |
| 7 | `mutation { addAccount }` (Parameterized with GraphQL Variables) | ![07 GraphiQL Add Account Variables](snapshots/graphql/07-graphiql-add-account-mutation-variables.png) |
| 8 | `mutation { updateAccount }` (Parameterized with GraphQL Variables) | ![08 GraphiQL Update Account](snapshots/graphql/08-graphiql-update-account-mutation.png) |
| 9 | `mutation { deleteAccount }` (Parameterized with GraphQL Variables) | ![09 GraphiQL Delete Account](snapshots/graphql/09-graphiql-delete-account-mutation.png) |
| 10 | `query { customers { bankAccounts } }` (One-to-Many) | ![10 GraphiQL Customers With Accounts](snapshots/graphql/10-graphiql-customers-with-accounts.png) |
| 11 | `query { accountsList { customer } }` (Many-to-One) | ![11 GraphiQL Accounts With Customer](snapshots/graphql/11-graphiql-accounts-with-customer.png) |

---

*Maintained by **HYNDI ELMEHDI**.*

# Expense API

A modular backend application for managing and analyzing financial expenses, built with NestJS, TypeScript, PostgreSQL, and Drizzle ORM.

Expense API follows Domain-Driven Design (DDD) principles and combines relational persistence, Redis caching, request-time Elasticsearch synchronization, and stream-driven projections.

The application provides the REST API for [Expense Web](https://github.com/mohammaDJ23/expense-web), with interactive API documentation through Swagger and OpenAPI.

## Overview

Expense API is the backend component of the Expense ecosystem. It provides the business functionality, data access, authentication, and infrastructure required to record and organize bills associated with locations, consumers, and receivers.

Rather than treating expenses as isolated transactions, the application organizes financial records around related business entities. This makes it possible to understand where expenses occurred, who consumed the associated goods or services, and who received the payment.

The backend separates domain functionality from shared infrastructure and distinguishes synchronous request handling from downstream projection processing. Read operations use a cache-first approach. Mutations persist changes in PostgreSQL and synchronize affected Redis cache entries and Elasticsearch documents within the request lifecycle. Separately, persisted changes are streamed through Debezium and Kafka for downstream projection processing.

## Features

### Bill Management

- Create, retrieve, update, and delete expense records.
- Associate bills with locations, consumers, and receivers.
- Provide bill lists and detailed financial records to the frontend.
- Support the related-entity selection workflows used when creating and updating bills.

### Entity Management

| Entity   | Description                                                     |
| -------- | --------------------------------------------------------------- |
| Bill     | Represents an individual expense record.                        |
| Location | Represents the place associated with an expense.                |
| Consumer | Represents an individual or entity consuming goods or services. |
| Receiver | Represents the recipient of a payment.                          |

These entities provide the business context required to organize and analyze expenses across different participants, places, and payment recipients.

```mermaid
flowchart LR
    BILL[Bill] --- LOCATION[Location]
    BILL --- CONSUMERS[Consumers]
    BILL --- RECEIVER[Receiver]
```

This diagram represents domain associations rather than physical database tables or foreign-key cardinalities.

### Search and Financial Analytics

The API supports the expense management and reporting workflows provided by Expense Web, including:

- Searching and browsing bills and their associated entities.
- Financial summaries and expense statistics.
- Historical expense analysis and time-based trends.
- Analysis of frequently associated locations, consumers, and receivers.
- Data retrieval for reporting and bill export workflows.

Elasticsearch provides search-oriented infrastructure, with affected documents synchronized during mutation requests. PostgreSQL remains the authoritative source of financial records.

### Authentication and Account Management

The application supports two authentication methods: **local authentication** and **Google authentication**. These are distinct authentication flows; credential and password-management operations belong exclusively to the local flow.

| Method                | Responsibility                                                               |
| --------------------- | ---------------------------------------------------------------------------- |
| Local authentication  | Account registration, credential-based login, and local password management. |
| Google authentication | Authentication through a Google account.                                     |

Local account functionality includes registration, login, forgot-password, and reset-password workflows. Password recovery and password resets apply only to local authentication; Google account credentials are managed by Google.

The authentication functionality is separated from expense-related domain operations, keeping identity concerns distinct from financial record management.

## Technology Stack

| Category               | Technology                                                                          |
| ---------------------- | ----------------------------------------------------------------------------------- |
| Runtime                | Node.js                                                                             |
| Language               | TypeScript                                                                          |
| Backend framework      | NestJS                                                                              |
| Architectural approach | Domain-Driven Design (DDD)                                                          |
| Relational database    | PostgreSQL                                                                          |
| ORM                    | Drizzle ORM                                                                         |
| Database migrations    | `dh-migration` (separate package)                                                   |
| Cache                  | Redis                                                                               |
| Event streaming        | Apache Kafka                                                                        |
| Change data capture    | Debezium                                                                            |
| Search and indexing    | Elasticsearch                                                                       |
| Data synchronization   | Request-time cache and search synchronization; downstream stream-driven projections |
| API architecture       | REST                                                                                |
| API documentation      | Swagger, OpenAPI                                                                    |
| Authentication         | Local, Google                                                                       |
| Containerization       | Docker                                                                              |
| Delivery               | Automated build and delivery workflows                                              |

## Architecture

### Domain-Driven Design

The backend follows a module-based architecture guided by Domain-Driven Design. Business functionality is organized around domains such as bills, locations, consumers, and receivers rather than placing all controllers, services, and persistence code into a single application-wide feature layer.

The architecture separates business behavior from HTTP delivery, storage, and external service integrations. The following are the logical DDD responsibilities; they do not prescribe particular folder names or imply a separate CQRS framework:

| Layer          | Responsibility                                                            |
| -------------- | ------------------------------------------------------------------------- |
| Domain         | Business concepts, domain rules, and relationships.                       |
| Application    | Coordination of use cases, read operations, and mutations.                |
| Presentation   | REST API operations and HTTP request/response contracts.                  |
| Infrastructure | Database access, caching, search, and integration with external services. |
| Projections    | Processing streamed changes downstream of the request lifecycle.          |

This separation keeps the business meaning of a bill independent from the mechanisms used to store, cache, or index it. NestJS modules and dependency injection provide the foundation for composing these responsibilities.

### Modular Organization

Each business module represents a focused area of the application. Module-specific behavior is kept within its domain, while infrastructure used across multiple domains is maintained at a global level.

| Functional area | Responsibility                                                  |
| --------------- | --------------------------------------------------------------- |
| Bill            | Expense record management and associations with other entities. |
| Location        | Management and retrieval of expense locations.                  |
| Consumer        | Management and retrieval of consumers associated with bills.    |
| Receiver        | Management and retrieval of payment recipients.                 |
| Authentication  | Local and Google authentication and local account recovery.     |
| Users           | User and account-related operations.                            |
| Analytics       | Financial summaries and data for dashboard workflows.           |

The functional areas above describe module responsibilities, not an assertion that each area corresponds to exactly one NestJS module.

### Project Structure

The source is organized around business modules and a shared, global infrastructure layer. Domain-specific operations are colocated within their respective modules, while integrations used by several modules are maintained centrally.

The following tree is a **logical representation of the module-based architecture**, not a verbatim filesystem listing. The bill module is expanded to illustrate the responsibilities of a domain module; the other modules are collapsed for readability. Directory names for unverified source files are illustrative.

```text
expense-api/
├── src/
│   ├── modules/                        # Business domains
│   │   ├── bill/
│   │   │   ├── domain/                 # Bill concepts, relationships and rules
│   │   │   ├── application/            # Bill use cases
│   │   │   │   ├── queries/            # List and item retrieval
│   │   │   │   └── mutations/          # Create, update and delete
│   │   │   ├── interfaces/             # REST API boundary
│   │   │   │   ├── controllers/        # HTTP endpoints
│   │   │   │   └── dto/                # API input/output contracts
│   │   │   ├── infrastructure/         # Domain-specific data access
│   │   │   │   ├── repository/         # Relational data operations
│   │   │   │   ├── cache/              # Domain-specific cache operations
│   │   │   │   └── search/             # Domain-specific search operations
│   │   │   ├── projections/            # Downstream stream-driven processing
│   │   │   └── bill.module.ts          # NestJS module composition
│   │   ├── location/
│   │   ├── consumer/
│   │   ├── receiver/
│   │   ├── authentication/             # Identity and authentication
│   │   │   ├── local/                  # Local credentials and password recovery
│   │   │   └── google/                 # Google authentication
│   │   ├── user/
│   │   └── analytics/                  # Financial reporting responsibilities
│   ├── infrastructure/                 # Global/shared integrations
│   │   ├── database/                   # PostgreSQL and Drizzle ORM
│   │   ├── cache/                      # Redis
│   │   ├── messaging/                  # Kafka / CDC event integration
│   │   ├── search/                     # Elasticsearch
│   │   └── configuration/              # Shared integration configuration
│   └── ...                             # Bootstrap and other shared code
├── scripts/
│   └── app/
│       ├── docker-entrypoint-development.sh
│       ├── docker-entrypoint-ci.sh
│       └── docker-entrypoint-production.sh
└── package.json
```

Database schema migrations are managed through the separate `dh-migration` package rather than an assumed migration folder in the API source tree.

### Bill Module

The bill module demonstrates how business functionality, data access, and projections work together in a single domain. Its boundary is the management of bills and their relationships with locations, consumers, and receivers.

| Responsibility              | Role within the bill module                                                                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| HTTP interface              | Expose bill operations to Expense Web through the REST API.                                                                                                  |
| Domain                      | Represent bill-related business concepts and associations.                                                                                                   |
| Read operations             | Retrieve bill data through a cache-first path, falling back to PostgreSQL.                                                                                   |
| Mutations                   | Persist bill creation, updates, and deletion in PostgreSQL, invalidate affected cache entries, and synchronize affected search documents within the request. |
| Domain-specific persistence | Express bill-related data operations using the shared database infrastructure.                                                                               |
| Cache integration           | Access bill-related cached data using the shared Redis infrastructure.                                                                                       |
| Search integration          | Index, update, or delete affected bill documents during mutation requests.                                                                                   |
| Projections                 | Process relevant streamed changes separately from request-time cache invalidation and search synchronization.                                                |
| Module composition          | Group the domain's functionality and its infrastructure dependencies.                                                                                        |

The module owns the business meaning of a bill operation. Global infrastructure supplies the underlying integration capabilities. The mutation workflow coordinates database persistence, cache invalidation, and search synchronization within the request. Stream-driven projections form a separate downstream processing path.

This organization keeps related business behavior together without embedding database, caching, or messaging connection management in every domain. It also distinguishes request-time synchronization from downstream event processing.

## Global Infrastructure

The global infrastructure layer provides the technical foundation shared by business modules. It centralizes integrations with external systems, while each domain decides how those systems are used for its own operations.

| Infrastructure      | Technology              | Responsibility                                                    |
| ------------------- | ----------------------- | ----------------------------------------------------------------- |
| Persistence         | PostgreSQL, Drizzle ORM | Authoritative relational storage and typed database access.       |
| Caching             | Redis                   | Cache-first reads and invalidation of affected cached data.       |
| Change data capture | Debezium                | Capture persisted database changes for downstream processing.     |
| Event streaming     | Apache Kafka            | Transport change events for asynchronous processing.              |
| Search              | Elasticsearch           | Maintain searchable document representations of application data. |

The following diagram shows the logical boundary between the HTTP API, domain modules, and shared infrastructure. It describes architectural responsibilities rather than a literal NestJS import or dependency graph.

```mermaid
flowchart TD
    WEB[Expense Web] --> HTTP[REST API]
    HTTP -.-> DOCS[Swagger / OpenAPI]

    subgraph MODULES[Business modules]
        BILL[Bills]
        LOCATION[Locations]
        CONSUMER[Consumers]
        RECEIVER[Receivers]
        AUTH[Authentication and users]
        ANALYTICS[Analytics]
    end

    HTTP --> MODULES

    subgraph GLOBAL[Global infrastructure]
        PERSIST[Database integration]
        CACHE[Cache integration]
        MESSAGING[Event-stream integration]
        SEARCH[Search integration]
    end

    MODULES --> GLOBAL
    PERSIST --> PG[(PostgreSQL)]
    CACHE --> REDIS[(Redis)]
    MESSAGING <--> KAFKA[Apache Kafka]
    SEARCH --> ES[(Elasticsearch)]
    PG --> CDC[Debezium]
    CDC --> KAFKA
```

### Persistence Infrastructure

PostgreSQL is the source of truth for application data. Drizzle ORM provides the TypeScript database access layer used by the domain modules to perform relational reads and mutations.

### Cache Infrastructure

Redis provides a shared cache for item retrieval. The cache-first path avoids a database read when the requested data is already cached. Mutation requests invalidate affected cached data after persistent records change, without waiting for the downstream projection pipeline.

### Messaging and Change Data Capture

Debezium and Kafka provide the change-data-capture and event-streaming infrastructure. This separates the transportation of persisted data changes from the domain-specific logic that processes them.

### Search Infrastructure

Elasticsearch stores searchable representations of application data. Mutation requests synchronize affected documents by indexing, updating, or deleting them as appropriate, while PostgreSQL remains the authoritative data store.

The global infrastructure designation describes the shared architectural layer; it does not imply that every integration is registered with NestJS's `@Global()` decorator.

## Request Lifecycle

Read and mutation operations follow different paths. Cached reads check Redis before querying PostgreSQL. Mutations persist their changes in PostgreSQL, invalidate affected Redis entries, and synchronize Elasticsearch within the request lifecycle. The downstream streaming and projection path is separate from these request-time operations.

### Read Operations — Cache First

```mermaid
sequenceDiagram
    autonumber
    participant Client as Expense Web
    participant API as REST API / Domain module
    participant Cache as Redis
    participant DB as PostgreSQL / Drizzle

    Client->>API: Request list or item
    API->>Cache: Look up requested data

    alt Cache hit
        Cache-->>API: Cached result
        API-->>Client: Return data
    else Cache miss
        Cache-->>API: No matching entry
        API->>DB: Execute read query
        DB-->>API: Database result
        API-->>Client: Return data
    end
```

For cached retrieval operations, Redis is checked first. When the requested data exists, it is returned without a PostgreSQL query. Otherwise, the API retrieves the data through Drizzle ORM. This is the cache-first read path; it does not imply that every search or analytical endpoint follows the same path.

### Mutations — Database First, Request-Time Synchronization

Create, update, and delete operations write to PostgreSQL first. The mutation workflow also invalidates affected Redis cache entries and performs the corresponding Elasticsearch document operations before completing the request. These operations do not depend on the asynchronous streaming pipeline.

```mermaid
flowchart TD
    CLIENT[Expense Web] -->|Create / Update / Delete| API[REST API]
    API --> MUTATION[Domain mutation]
    MUTATION -->|Persist change| DB[(PostgreSQL)]
    DB -->|Successful write| SYNC[Request-time synchronization]
    SYNC -->|Invalidate affected entries| REDIS[(Redis)]
    SYNC -->|Index / Update / Delete| ES[(Elasticsearch)]
    REDIS --> DONE[Complete mutation request]
    ES --> DONE
    DONE -->|HTTP response| CLIENT
```

The diagram represents the request's synchronization responsibilities, not a guarantee that cache and search operations execute concurrently or in a particular order.

| Mutation | PostgreSQL    | Redis                             | Elasticsearch   |
| -------- | ------------- | --------------------------------- | --------------- |
| Create   | Insert record | Invalidate affected cache entries | Index document  |
| Update   | Update record | Invalidate affected cache entries | Update document |
| Delete   | Delete record | Invalidate affected cache entries | Delete document |

## Event-Driven Processing and Data Consistency

### Change Data Capture and Event Streaming

Debezium and Apache Kafka form the change-data-capture and event-streaming portion of the infrastructure. Database changes are captured and transported for downstream processing, independently of request-time cache invalidation and search synchronization.

### Stream-Driven Projections

Projections operate downstream of the event stream. They process relevant change events separately from the synchronous mutation workflow. The HTTP mutation does not wait for Debezium, Kafka, or downstream projections to perform its cache invalidation and Elasticsearch synchronization.

```mermaid
flowchart TD
    CLIENT[Expense Web] --> API[REST API / Domain mutation]
    API -->|Persist change| DB[(PostgreSQL)]

    subgraph REQUEST[Request-time synchronization]
        SYNC[Mutation synchronization]
        CACHE[(Redis)]
        SEARCH[(Elasticsearch)]
        COMPLETE[Complete request]
        SYNC -->|Invalidate cache| CACHE
        SYNC -->|Index / Update / Delete| SEARCH
        CACHE --> COMPLETE
        SEARCH --> COMPLETE
    end

    subgraph STREAM[Asynchronous event processing]
        CDC[Debezium]
        KAFKA[Apache Kafka]
        PROJECTION[Stream-driven projections]
        CDC --> KAFKA
        KAFKA --> PROJECTION
    end

    DB -->|Successful write| SYNC
    DB -->|Captured changes| CDC
    COMPLETE -->|HTTP response| CLIENT
```

This separation keeps the mutation request responsible for its own cache and search synchronization, while downstream projections process changes received through the streaming infrastructure. The specific outputs and side effects of individual stream-driven projections are not represented in this diagram.

### Consistency Model

PostgreSQL remains the source of truth. Redis caches and Elasticsearch documents are derived representations that need to remain aligned with persisted data.

By invalidating affected cache entries and synchronizing affected Elasticsearch documents during the mutation request, the API reduces the stale-data window that would otherwise result from relying exclusively on asynchronous change processing. Subsequent requests do not need to wait for downstream projections to perform these request-time operations.

This is a request-time consistency strategy, not a claim of a single atomic transaction across PostgreSQL, Redis, and Elasticsearch. Cross-system failure handling, concurrent access, and Elasticsearch search refresh behavior can still affect visibility and consistency.

## Database and Migrations

### PostgreSQL and Drizzle ORM

PostgreSQL provides relational persistence for bills and their associated entities. Drizzle ORM provides TypeScript-oriented database access and schema definitions.

The relational database is the authoritative store for financial records. The cache and search index complement PostgreSQL but do not replace it as the primary data store.

### `dh-migration`

Database schema migrations are managed using **`dh-migration`**, a separate package dedicated to the migration workflow.

Keeping migrations separate from the API runtime distinguishes database schema evolution from application request handling and supports the management of schema changes across environments.

The migration package is responsible for the migration workflow; no additional migration CLI commands or automatic startup behavior are assumed here.

## API Documentation

Expense API uses **Swagger** to document its REST API through an OpenAPI contract.

Swagger provides an interactive interface for exploring the API operations, request schemas, and response models exposed by the backend. The OpenAPI specification also provides a machine-readable contract for client integrations.

The API covers the following functional areas:

| Area           | Responsibility                                                                  |
| -------------- | ------------------------------------------------------------------------------- |
| Bills          | Expense creation, retrieval, updates, deletion, and related entity information. |
| Locations      | Location management and retrieval.                                              |
| Consumers      | Consumer management and retrieval.                                              |
| Receivers      | Receiver management and retrieval.                                              |
| Authentication | Local and Google authentication and local password recovery.                    |
| Users          | Account-related operations.                                                     |
| Analytics      | Financial summaries and dashboard data.                                         |

Refer to the application's Swagger documentation for the actual endpoint paths, HTTP methods, request and response schemas, and authentication requirements.

### Frontend Integration

[Expense Web](https://github.com/mohammaDJ23/expense-web) consumes the backend's REST API. The frontend uses Orval to generate TypeScript models, API client functions, and React Query integrations from an OpenAPI specification.

```mermaid
flowchart LR
    API[Expense API] --> SWAGGER[Swagger / OpenAPI contract]
    SWAGGER --> ORVAL[Orval code generation]
    ORVAL --> WEB[Expense Web API client]
    WEB <-->|REST requests and responses| API
```

This contract-driven approach provides a shared description of the backend API and reduces the need to manually duplicate request and response models in the frontend.

## Getting Started

### Prerequisites

- Git
- Node.js and the package manager used by the repository
- Docker and the supporting infrastructure required by the selected environment

Clone the repository:

```bash
git clone https://github.com/mohammaDJ23/expense-api.git
cd expense-api
```

### Configuration

Before starting the application, configure the required environment variables and secrets for the selected environment. Keep secrets out of version control.

### Running the Application

The application provides dedicated Docker entrypoint scripts for development, continuous integration, and production. Run the appropriate script defined in `package.json`.

**Development**

```bash
npm run start:docker:development
```

**Continuous integration**

```bash
npm run start:docker:ci
```

**Production**

```bash
npm run start:docker:production
```

### Available Startup Scripts

| Package script             | Entrypoint                                            |
| -------------------------- | ----------------------------------------------------- |
| `start:docker:development` | `bash ./scripts/app/docker-entrypoint-development.sh` |
| `start:docker:ci`          | `bash ./scripts/app/docker-entrypoint-ci.sh`          |
| `start:docker:production`  | `bash ./scripts/app/docker-entrypoint-production.sh`  |

These package scripts delegate to the corresponding environment-specific entrypoints, keeping the startup workflow encapsulated in the repository's scripts.

## Containerization and Delivery

The application uses Docker-based environments for development, CI, and production, with separate entrypoints for each workflow.

The infrastructure includes PostgreSQL, Redis, Kafka, Debezium, and Elasticsearch. The application's environment-specific configuration determines how those services are connected and made available to the backend.

The project also includes automated delivery workflows. The environment-specific startup scripts separate application launch behavior from the business modules and provide dedicated entrypoints for each environment.

## Technical Highlights

- Domain-Driven Design with module-oriented separation of business responsibilities.
- Shared global infrastructure for persistence, caching, event processing, and search.
- Cache-first read operations backed by PostgreSQL and Drizzle ORM.
- Database-first mutations with request-time cache invalidation.
- Request-time synchronization of Elasticsearch documents on creation, updates, and deletion.
- Separate stream-driven projections downstream of Kafka.
- Apache Kafka and Debezium for event streaming and change data capture.
- Separate database migration tooling through `dh-migration`.
- Local and Google authentication, with password recovery dedicated to local accounts.
- Swagger/OpenAPI documentation and contract-driven frontend integration.
- Environment-specific Docker entrypoint scripts for development, CI, and production.

## Related Projects

| Repository                                                | Description                                                                                                       |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [Expense API](https://github.com/mohammaDJ23/expense-api) | Backend application providing domain functionality, persistence, authentication, and infrastructure integrations. |
| [Expense Web](https://github.com/mohammaDJ23/expense-web) | React and TypeScript frontend for managing and analyzing expenses.                                                |

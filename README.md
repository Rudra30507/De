# DevConnect

> A Spring Boot RESTful backend for managing **Developers** and their **Projects**, built with clean layered architecture and thread-safe in-memory storage.

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![REST API](https://img.shields.io/badge/API-REST%20JSON-0288D1?style=for-the-badge)

---

## Tech Stack

| Layer / Area | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Java 17 | Core backend language |
| **Framework** | Spring Boot `4.1.2` (`spring-boot-starter-webmvc`) | REST controllers, dependency injection, embedded web server |
| **Serialization** | Jackson (via Spring WebMVC) | Automatic Java object ↔ JSON conversion |
| **Storage (Current)** | `ConcurrentHashMap` + `AtomicLong` | Thread-safe in-memory storage & auto-incrementing IDs |
| **Build Tool** | Apache Maven (`mvnw` / `mvnw.cmd`) | Dependency management and project build |
| **Testing** | Spring Boot Test / JUnit (`spring-boot-starter-webmvc-test`) | Application context and test support |
| **Server Config** | `application.properties` | App name `DevConnect`, running on port `8080` |

---

## Architecture Overview

DevConnect follows a **Controller → Service (Interface) → Service Implementation → Model** architecture.

```mermaid
flowchart LR
    Client["Client / Postman / cURL"]

    subgraph Controllers ["Controller Layer (@RestController)"]
        HC["HealthController\n/health, /api/v1/status"]
        DC["DeveloperController\n/api/v1/developers"]
        PC["ProjectController\n/api/v1/projects"]
    end

    subgraph Services ["Service Layer (Interfaces)"]
        DSI["DeveloperService"]
        PSI["ProjectService"]
    end

    subgraph Implementations ["Service Implementations (@Service)"]
        DSImpl["DeveloperServiceImpl"]
        PSImpl["ProjectServiceImpl"]
    end

    subgraph Store ["In-Memory Thread-Safe Storage"]
        DevMap[("developerStore\nConcurrentHashMap + AtomicLong")]
        ProjMap[("projectStore\nConcurrentHashMap + AtomicLong")]
    end

    Client -->|HTTP JSON| HC
    Client -->|HTTP JSON| DC
    Client -->|HTTP JSON| PC

    DC --> DSI
    PC --> PSI

    DSI -.->|implements| DSImpl
    PSI -.->|implements| PSImpl

    DSImpl --> DevMap
    PSImpl --> ProjMap
```

---

## Data Model (Entity Relationship)

Each `Project` links to a `Developer` via `developerId`.

```mermaid
erDiagram
    DEVELOPER {
        Long id PK
        String name
        String email
        String password
        String bio
        String city
        String phoneNumber
        List_String skills
        String linkedInURL
        String githubInURL
        Double yearsOfExperience
        LocalDateTime createdAt
    }

    PROJECT {
        Long id PK
        Long developerId FK
        String title
        String description
        List_String techStack
        String githubUrl
        String liveUrl
        String status
        LocalDateTime createdAt
        LocalDateTime updatedAt
    }

    DEVELOPER ||--o{ PROJECT : "owns (via developerId)"
```

---

## Request Lifecycle Flows

### 1. Creating a Developer (with Duplicate Detection)

```mermaid
sequenceDiagram
    autonumber
    actor User as Client
    participant Ctrl as DeveloperController
    participant Svc as DeveloperServiceImpl
    participant Store as developerStore (ConcurrentHashMap)

    User->>Ctrl: POST /api/v1/developers (JSON)
    Ctrl->>Svc: addDeveloper(developer)
    Svc->>Store: Check existing email or phoneNumber
    alt Duplicate email or phone found
        Svc-->>Ctrl: null
        Ctrl-->>User: 409 Conflict
    else Unique developer
        Svc->>Store: Assign AtomicLong ID & put(id, developer)
        Svc-->>Ctrl: Saved Developer
        Ctrl-->>User: 201 Created + Developer JSON
    end
```

### 2. Partial Update on a Project (`PATCH`)

```mermaid
sequenceDiagram
    autonumber
    actor User as Client
    participant Ctrl as ProjectController
    participant Svc as ProjectServiceImpl
    participant Store as projectStore (ConcurrentHashMap)

    User->>Ctrl: PATCH /api/v1/projects/{id} (Map of fields)
    Ctrl->>Svc: updateProject(id, updates)
    Svc->>Store: get(id)
    alt Project not found or updates null
        Svc-->>Ctrl: null
        Ctrl-->>User: 404 Not Found
    else Project exists
        Svc->>Svc: Update provided fields & set updatedAt = now()
        Svc-->>Ctrl: Updated Project
        Ctrl-->>User: 200 OK + Project JSON
    end
```

---

## Folder Structure

```text
DevConnect-main/
├── .mvn/wrapper/
│   └── maven-wrapper.properties
├── src/
│   ├── main/
│   │   ├── java/com/devconnect/DevConnect/
│   │   │   ├── DevConnectApplication.java          # Spring Boot entry point
│   │   │   ├── controller/
│   │   │   │   ├── HealthController.java           # /health & /api/v1/status
│   │   │   │   ├── DeveloperController.java        # /api/v1/developers endpoints
│   │   │   │   └── ProjectController.java          # /api/v1/projects endpoints
│   │   │   ├── model/
│   │   │   │   ├── Developer.java                  # Developer POJO
│   │   │   │   └── Project.java                    # Project POJO
│   │   │   └── service/
│   │   │       ├── DeveloperService.java           # Developer service interface
│   │   │       ├── ProjectService.java             # Project service interface
│   │   │       └── Impl/
│   │   │           ├── DeveloperServiceImpl.java   # In-memory Developer logic
│   │   │           └── ProjectServiceImpl.java     # In-memory Project logic
│   │   └── resources/
│   │       └── application.properties              # App name & server port (8080)
│   └── test/
│       └── java/com/devconnect/DevConnect/
│           └── DevConnectApplicationTests.java     # Spring context load test
├── mvnw                                            # Maven wrapper (Unix)
├── mvnw.cmd                                        # Maven wrapper (Windows)
└── pom.xml                                         # Maven configuration & dependencies
```

---

## API Reference (Implemented So Far)

Base URL: `http://localhost:8080`

### Health & Status
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns plain-text health check message |
| `GET` | `/api/v1/status` | Returns JSON with `Service`, `Status`, `Version`, and `Timestamp` |

### Developers (`/api/v1/developers`)
| Method | Endpoint | Description | Status Codes |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/developers` | Fetch all developers | `200 OK` |
| `GET` | `/api/v1/developers/{id}` | Fetch a developer by ID | `200 OK`, `404 Not Found` |
| `GET` | `/api/v1/developers/search?skill={skill}` | Search developers having a specific skill | `200 OK` |
| `POST` | `/api/v1/developers` | Register a new developer (checks duplicate email/phone) | `201 Created`, `409 Conflict` |
| `PUT` | `/api/v1/developers/{id}` | Replace an existing developer record | `200 OK`, `404 Not Found` |
| `PATCH` | `/api/v1/developers/{id}` | *WIP — currently throws `UnsupportedOperationException`* | — |

### Projects (`/api/v1/projects`)
| Method | Endpoint | Description | Status Codes |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/projects` | Fetch all projects | `200 OK` |
| `GET` | `/api/v1/projects/developer/{developerId}` | Fetch all projects belonging to a developer | `200 OK` |
| `POST` | `/api/v1/projects` | Create a new project | `201 Created`, `400 Bad Request` |
| `PUT` | `/api/v1/projects/{id}` | Replace an existing project | `200 OK`, `404 Not Found` |
| `PATCH` | `/api/v1/projects/{id}` | Partially update project fields & refresh `updatedAt` | `200 OK`, `404 Not Found` |
| `DELETE` | `/api/v1/projects/{id}` | Delete a project by ID | `204 No Content`, `404 Not Found` |

---

## Getting Started

### Prerequisites
- **Java 17** or higher

### Run the Application

**Windows (PowerShell / CMD):**
```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**
```bash
./mvnw spring-boot:run
```

Once started, test the health endpoint:
```bash
curl http://localhost:8080/health
```

### Run Tests
```powershell
.\mvnw.cmd test
```

---

## Current Status & Next Milestones

- [x] Spring Boot project setup & health/status endpoints
- [x] `Developer` & `Project` domain models
- [x] Thread-safe in-memory storage (`ConcurrentHashMap` + `AtomicLong`)
- [x] Developer `GET`, `GET by ID`, `search by skill`, `POST` (duplicate check), `PUT`
- [x] Full Project CRUD (`GET`, `GET by developerId`, `POST`, `PUT`, `PATCH`, `DELETE`)
- [ ] Complete `PATCH /api/v1/developers/{id}` implementation
- [ ] Database persistence (Spring Data JPA) & validation

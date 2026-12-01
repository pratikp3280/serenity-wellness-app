# ☕ Serenity Backend

A **Java Spring Boot REST API** that supports authentication, mood tracking, analytics and testimonial management for the Serenity Wellness Application.

[![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot 4.1.2](https://img.shields.io/badge/Spring_Boot-4.1.2-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?logo=spring&logoColor=white)](https://spring.io/projects/spring-data-jpa)
[![Hibernate](https://img.shields.io/badge/Hibernate-59666C?logo=hibernate&logoColor=white)](https://hibernate.org/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Flyway](https://img.shields.io/badge/Flyway-CC0200?logo=flyway&logoColor=white)](https://documentation.red-gate.com/flyway)
[![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/)

---

## ✨ Overview

The Serenity backend exposes a REST API consumed by the React frontend. It authenticates users with **server-side HTTP sessions** and **CSRF protection**, stores application data in **MySQL** through **Spring Data JPA / Hibernate**, and manages the database schema with **Flyway** migrations.

```text
React Frontend → Spring Boot REST API → Spring Data JPA / Hibernate → MySQL
```

| Capability | Description |
|---|---|
| **Authentication** | Registration, login, logout and current-user lookup |
| **Mood tracking** | Create mood entries and retrieve mood history |
| **Analytics** | Mood analytics overview for the authenticated user |
| **Testimonials** | Submit and update testimonials; publicly list approved testimonials |

The production backend is hosted on **Railway**.

The frontend reaches this API through same-origin `/api/*` routes: the Vite development proxy locally and a Cloudflare Pages Function in production. See the [Serenity Frontend README](../Frontend/README.md) for details.

---

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| **Java 21** | Programming language and runtime |
| **Spring Boot 4.1.2** | Application framework |
| **Spring Web MVC** | REST controllers and HTTP handling |
| **Spring Security** | Authentication, session security and CSRF protection |
| **Spring Data JPA** | Repository-based data access |
| **Hibernate** | ORM and schema validation |
| **MySQL** | Relational database |
| **Flyway** | Versioned database migrations |
| **Maven Wrapper** | Build tooling without a separate Maven installation |
| **Docker** | Containerized production build |

---

## 📋 Prerequisites

> [!IMPORTANT]
> Make sure the following are available before you begin.

- **Java 21** (JDK)
- **MySQL** running locally
- **Git**

Maven does not need to be installed separately. The Maven Wrapper (`mvnw` / `mvnw.cmd`) is included in the repository.

---

## 🚀 Getting Started

### 1. Navigate to the backend directory

From the repository root:

```bash
cd Backend
```

### 2. Set up the local MySQL database

1. **Start MySQL** on your machine.
2. **Connect** using an administrator account (for example, `root`):

   ```bash
   mysql -u root -p
   ```

3. **Create** the `serenity_db` database, then **create** the `serenity_local` user and **grant** it privileges on that database:

   ```sql
   CREATE DATABASE serenity_db;
   CREATE USER 'serenity_local'@'localhost' IDENTIFIED BY 'your_local_password';
   GRANT ALL PRIVILEGES ON serenity_db.* TO 'serenity_local'@'localhost';
   FLUSH PRIVILEGES;
   ```

4. **Exit** the MySQL client:

   ```sql
   EXIT;
   ```

> [!WARNING]
> Choose **your own local database password**. Never use production database credentials locally.

### 3. Configure environment variables

The application reads its database connection and runtime settings from **environment variables**.

| Variable | Purpose | Local example |
|---|---|---|
| `DB_URL` | JDBC connection URL | `jdbc:mysql://localhost:3306/serenity_db` |
| `DB_USERNAME` | Database user | `serenity_local` |
| `DB_PASSWORD` | Database password | Your local password |
| `PORT` | HTTP port of the backend | `8080` |
| `CORS_ALLOWED_ORIGINS` | Browser origin(s) allowed to call the API | `http://localhost:5173` |
| `SECURE_COOKIES` | Whether cookies are marked `Secure` | `false` |

**Windows PowerShell**

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/serenity_db"
$env:DB_USERNAME = "serenity_local"
$env:DB_PASSWORD = "your_local_password"
$env:PORT = "8080"
$env:CORS_ALLOWED_ORIGINS = "http://localhost:5173"
$env:SECURE_COOKIES = "false"
```

**macOS / Linux**

```bash
export DB_URL="jdbc:mysql://localhost:3306/serenity_db"
export DB_USERNAME="serenity_local"
export DB_PASSWORD="your_local_password"
export PORT="8080"
export CORS_ALLOWED_ORIGINS="http://localhost:5173"
export SECURE_COOKIES="false"
```

> [!NOTE]
> Environment variables set this way apply **only to the current terminal session**. Set them again whenever you open a new terminal.

> [!NOTE]
> When the frontend runs through the Vite development server, it forwards `/api/*` requests to `http://127.0.0.1:8080`. Keep `PORT` at `8080` for that setup.

**Why `SECURE_COOKIES=false` locally?** Local development serves the backend over plain HTTP (`http://localhost`), and `Secure` cookies are only intended for HTTPS connections. In production, traffic is served over HTTPS, so secure cookies are used.

### 4. Run the backend

**Windows PowerShell**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux**

```bash
./mvnw spring-boot:run
```

The application starts at:

```text
http://localhost:8080
```

### 5. Verify the backend is running

Open the health endpoint:

```text
http://localhost:8080/api/health
```

Expected response:

```json
{
  "status": "UP",
  "application": "Serenity"
}
```

---

## 🗄️ Database and Migrations

| Item | Location |
|---|---|
| JPA entities | `src/main/java/com/serenity/entity/` |
| Repository interfaces | `src/main/java/com/serenity/repository/` |
| Flyway migrations | `src/main/resources/db/migration/` |

### How schema management works

- **Flyway** applies pending SQL migrations automatically when the application starts.
- **Hibernate** validates the schema against the entity mappings. It does **not** generate or modify tables.

This behavior is controlled by:

```properties
spring.jpa.hibernate.ddl-auto=validate
```

Schema changes therefore always go through Flyway migrations, never through Hibernate.

### Core entities

| Entity | Responsibility |
|---|---|
| `User` | Registered user information |
| `MoodEntry` | Selected mood, optional journal note and recording timestamp |
| `Testimonial` | User ratings, feedback and moderation status |

> [!IMPORTANT]
> A `breathing_sessions` table exists in the Flyway migration history, but it is **not** integrated into a corresponding JPA entity, repository or REST API.

> [!WARNING]
> **Production Migration Safety:** Never modify Flyway migrations that have already been applied to production. Create new migrations for future schema changes.

---

## 🔌 API Reference

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/health` | Public | Backend health check |
| `GET` | `/api/auth/csrf` | Public | Initializes CSRF protection |
| `POST` | `/api/auth/register` | Public + CSRF | Registers a user |
| `POST` | `/api/auth/login` | Public + CSRF | Authenticates a user |
| `GET` | `/api/auth/me` | Authenticated | Retrieves the current user |
| `POST` | `/api/auth/logout` | Authenticated + CSRF | Logs out the current user |
| `POST` | `/api/moods` | Authenticated + CSRF | Creates a mood entry |
| `GET` | `/api/moods` | Authenticated | Retrieves the user's mood history |
| `GET` | `/api/analytics/overview` | Authenticated | Retrieves mood analytics |
| `POST` | `/api/testimonials` | Authenticated + CSRF | Submits or updates a testimonial |
| `GET` | `/api/testimonials/me` | Authenticated | Retrieves the current user's testimonial |
| `GET` | `/api/testimonials` | Public | Retrieves approved testimonials |
| `GET` | `/api/testimonials/summary` | Public | Retrieves approved testimonial statistics |

> [!NOTE]
> **Public** means no login is required. It does **not** mean CSRF protection is skipped: `POST /api/auth/register` and `POST /api/auth/login` are publicly accessible but still require a valid CSRF token.

---

## 🔐 Authentication and Security

> [!IMPORTANT]
> **Serenity uses server-side HTTP session authentication, not JWT authentication.**

| Security Component | Implementation |
|---|---|
| Authentication | Server-side HTTP sessions |
| Session cookie | `JSESSIONID` |
| CSRF cookie | `XSRF-TOKEN` |
| CSRF request header | `X-XSRF-TOKEN` |
| Password hashing | BCrypt |
| Session creation policy | `IF_REQUIRED` |
| Security context repository | `HttpSessionSecurityContextRepository` |

### How it works

- **Spring Security** maintains the authenticated user's security context in an HTTP session.
- The frontend obtains a CSRF token by calling `GET /api/auth/csrf`.
- The frontend sends that token in the `X-XSRF-TOKEN` request header.
- The `XSRF-TOKEN` cookie is **intentionally readable by JavaScript**, so the frontend can copy its value into the header.
- The `JSESSIONID` session cookie is **HttpOnly**.
- The frontend API client (`src/services/api.js`) implements its side of this flow: it initializes CSRF protection before state-changing requests, reads the `XSRF-TOKEN` cookie and sends browser credentials with API requests.
- **All state-changing requests require CSRF protection**, including requests to the publicly accessible registration and login endpoints.

### CSRF request flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Spring Boot with Spring Security

    B->>S: GET /api/auth/csrf
    S-->>B: Initializes CSRF protection and sets XSRF-TOKEN cookie
    B->>B: Reads XSRF-TOKEN cookie
    B->>S: State-changing request with X-XSRF-TOKEN header
    S->>S: Spring Security processes the protected request
    S-->>B: API response
```

> [!NOTE]
> For authenticated endpoints, the browser also sends the `JSESSIONID` session cookie with the request.

---

## 🏗️ Backend Architecture

Requests pass through Spring Security before reaching the application layers.

```mermaid
flowchart TB
    A["React frontend"] --> B["REST API"]
    B --> C["Spring Security"]
    C --> D["Controller"]
    D --> E["Service"]
    E --> F["Repository<br/>Spring Data JPA / Hibernate"]
    F --> G[("MySQL database")]
```

| Layer | Responsibility |
|---|---|
| **Controller** | Handles incoming HTTP requests and API responses |
| **Service** | Contains application business logic |
| **Repository** | Handles persistence through Spring Data JPA |
| **Entity** | Represents persistent application data |
| **MySQL** | Stores application records |

---

## 📁 Project Structure

```text
Backend/
├── .mvn/
│   └── wrapper/                  Maven Wrapper configuration
│
├── src/
│   ├── main/
│   │   ├── java/com/serenity/
│   │   │   ├── config/           Security and password configuration
│   │   │   ├── controller/       REST API controllers
│   │   │   ├── converter/        JPA attribute converters
│   │   │   ├── demo/             Optional repository demo runner
│   │   │   ├── dto/              API request and response objects
│   │   │   ├── entity/           JPA entities
│   │   │   ├── enums/            Application enumerations
│   │   │   ├── exception/        Exception handling
│   │   │   ├── repository/       Spring Data JPA repositories
│   │   │   ├── service/          Business logic
│   │   │   └── SerenityBackendApplication.java
│   │   │
│   │   └── resources/
│   │       ├── db/migration/     Flyway SQL migrations
│   │       └── application.properties
│   │
│   └── test/
│       └── java/com/serenity/
│           └── SerenityBackendApplicationTests.java
│
├── Dockerfile
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

---

## 🧪 Build and Test

Run the full Maven verification from the `Backend/` directory.

**Windows PowerShell**

```powershell
.\mvnw.cmd clean verify
```

**macOS / Linux**

```bash
./mvnw clean verify
```

This lifecycle cleans previous build output, compiles the application, runs the available tests and verifies the build.

> [!WARNING]
> **Test coverage is minimal.** The current automated test suite contains a Spring Boot **context-load test** (`SerenityBackendApplicationTests.java`). It confirms that the application context initializes, but it does **not** provide comprehensive controller, service or database integration coverage.

---

## 🐳 Docker Deployment

The backend is containerized with `Backend/Dockerfile` and hosted on **Railway** in production.

| Detail | Description |
|---|---|
| **Build type** | Multi-stage Docker build |
| **Build stage** | Java 21 JDK |
| **Runtime stage** | Java 21 JRE |
| **Runtime user** | Non-root Linux user |
| **Tests** | The Docker build uses `-DskipTests` |

> [!IMPORTANT]
> Because the Docker build skips tests, run Maven verification separately (`clean verify`, see [Build and Test](#-build-and-test)) before deploying.

The full production deployment architecture is documented in the main Serenity README.

---

## ⚠️ Current Backend Limitations

1. **Minimal automated tests:** the test suite currently covers only application context loading.
2. **In-memory sessions:** a shared persistent session store is not configured; sessions are stored in memory.
3. **No moderation interface:** testimonial moderation does not yet have an administrator API or dashboard.
4. **`breathing_sessions` is not implemented at application level:** the migration exists, but there is no entity, repository or REST API for it. This matches the frontend, where guided session completion history and reflection responses are not persisted to the backend.
5. **No CI:** GitHub Actions CI and automated Pull Request checks are not yet implemented.

---

## 📚 Related Documentation

- [Main Serenity README](../README.md): application overview, architecture, database design, screenshots, local setup and deployment instructions.
- [Serenity Frontend README](../Frontend/README.md): frontend setup, structure and API proxy configuration.
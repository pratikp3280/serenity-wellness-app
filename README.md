# 🌿 Serenity — Wellness Application

*Still your mind. Find your center.*

Serenity is a full-stack wellness web application for **mood tracking**, **personal wellness insights**, **guided breathing activities** and interactive wellness experiences. It combines a **React** frontend with a **Java Spring Boot** REST API and a **MySQL** database.

**Repository:** [pratikp3280/serenity-wellness-app](https://github.com/pratikp3280/serenity-wellness-app)

<!-- Add the live application link here once the production URL is confirmed. -->

[![React 19](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-JSX-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Tailwind CSS 3](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot 4.1.2](https://img.shields.io/badge/Spring_Boot-4.1.2-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![Hibernate](https://img.shields.io/badge/Hibernate-59666C?logo=hibernate&logoColor=white)](https://hibernate.org/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Flyway](https://img.shields.io/badge/Flyway-CC0200?logo=flyway&logoColor=white)](https://documentation.red-gate.com/flyway)

[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?logo=cloudflarepages&logoColor=white)](https://developers.cloudflare.com/pages/)
[![Railway](https://img.shields.io/badge/Railway-0B0D0E?logo=railway&logoColor=white)](https://railway.com/)

<details open>
<summary><strong>📚 README Outline — Navigate the Documentation</strong></summary>

<br>

1. ✨ [Project Overview](#1-project-overview)
2. 🖥️ [Application Preview](#2-application-preview)
3. 🎯 [Features and Functionalities](#3-features-and-functionalities)
4. 🧰 [Technology Stack](#4-technology-stack)
5. 🏗️ [Application Architecture](#5-application-architecture)
6. ⚙️ [Technical Highlights](#6-technical-highlights)
7. 🔌 [API Documentation](#7-api-documentation)
8. 🗄️ [Database Design](#8-database-design)
9. 📁 [Project Structure](#9-project-structure)
10. 🚀 [Getting Started](#10-getting-started)
11. 🧪 [Testing and Verification](#11-testing-and-verification)
12. ☁️ [Deployment](#12-deployment)
13. ⚠️ [Limitations and Future Improvements](#13-limitations-and-future-improvements)
14. 🤝 [Contributing](#14-contributing)
15. 📜 [License](#15-license)
16. 👨‍💻 [Author](#16-author)

</details>

---

## 1. Project Overview

Serenity gives users an accessible space to record how they feel, review their mood over time and explore guided wellness experiences. Its main capabilities are:

- **Account management:** registration, login and logout with server-side session authentication.
- **Mood tracking:** record a mood with an optional note and review earlier entries.
- **Mood analytics:** view mood statistics and wellness insights retrieved from the backend.
- **Testimonials:** submit feedback and ratings, and view approved testimonials.
- **Guided wellness experiences:** programs, mood-based sessions, timers, breathing activities and wellness articles in the frontend.

### How the layers work together

| Layer | Responsibility |
|---|---|
| **React frontend** | Pages, navigation, animations and all user interaction |
| **Spring Boot REST API** | Authentication, session and CSRF protection, business logic and data access |
| **MySQL database** | Persistent storage for users, mood entries and testimonials, with the schema managed by Flyway |

The frontend always calls the API through same-origin `/api/*` routes. A Vite proxy handles those routes locally, and a Cloudflare Pages Function handles them in production. This design supports Serenity's session cookies and CSRF protection.

> [!NOTE]
> Not every screen is backed by persistent data. Mood tracking, analytics, authentication and testimonials use the backend, while programs, blogs and guided sessions are frontend-managed. See [Features and Functionalities](#3-features-and-functionalities) and [Limitations and Future Improvements](#13-limitations-and-future-improvements).

---

## 2. Application Preview

Screenshots of the application are stored in the repository under `docs/screenshots/`.

| Experience | Location | Screens covered |
|---|---|---|
| **Desktop** | `docs/screenshots/desktop/` | Dashboard, Homepage, Mood check-in, Mood analytics, Guided breathing, Blogs |
| **Mobile** | `docs/screenshots/mobile/` | Homepage, Dashboard, Analytics |

<!--
Insert the verified screenshot tags here after confirming the exact filenames, for example:

### Desktop Experience
![Serenity dashboard on desktop](docs/screenshots/desktop/<exact-filename>.png)

### Mobile Experience
![Serenity dashboard on mobile](docs/screenshots/mobile/<exact-filename>.png)
-->

---

## 3. Features and Functionalities

Each feature is labeled by where its data lives:

- **Backend-persisted:** stored and retrieved through the Spring Boot API.
- **Frontend-managed:** maintained in frontend JavaScript data or browser state.
- **Illustrative:** sample content that does not represent real records.

### Authentication and account management

| Capability | Data source | Details |
|---|---|---|
| Registration and login | Backend-persisted | `POST /api/auth/register`, `POST /api/auth/login` |
| Logout and current user | Backend-persisted | `POST /api/auth/logout`, `GET /api/auth/me` |
| Route protection | Frontend | Implemented in `Frontend/src/App.jsx` |
| Account page | Frontend | Displays account-related information |

### Mood tracking, history and analytics

| Capability | Data source | Details |
|---|---|---|
| **Mood check-in** | Backend-persisted | Records the current mood and an optional note through `POST /api/moods` |
| **Mood history** | Backend-persisted | Displays previously recorded entries through `GET /api/moods` |
| **Analytics** | Backend-persisted | Mood statistics and wellness insights from `GET /api/analytics/overview` |

### Guided wellness experiences and breathing exercises

| Capability | Data source | Details |
|---|---|---|
| **Programs** | Frontend-managed | Wellness program content is maintained in frontend JavaScript data |
| **Guided sessions** | Frontend-managed | Mood-based activities, timers and interactive guidance run in the browser |
| **Guided breathing** | Frontend-managed | Runs in the browser; completion history and reflection responses are **not** persisted |

### Testimonials

| Capability | Data source | Details |
|---|---|---|
| Submit or update a testimonial | Backend-persisted | `POST /api/testimonials` |
| View your own testimonial | Backend-persisted | `GET /api/testimonials/me` |
| Public testimonials and summary | Backend-persisted | `GET /api/testimonials` and `GET /api/testimonials/summary` cover approved testimonials |

### Other application experiences

| Capability | Data source | Details |
|---|---|---|
| **Homepage** | Frontend | Introduces Serenity and its wellness experiences |
| **Blogs** | Frontend-managed | Articles are maintained in frontend data |
| **Notification cards** | Illustrative | Sample content; scheduled notifications are not implemented |
| **Leaderboard** | Illustrative | Static sample data; not live user rankings |

---

## 4. Technology Stack

Only versions confirmed in the project documentation are listed. Exact dependency versions are defined in `Frontend/package.json` and `Backend/pom.xml`.

### Frontend

| Technology | Purpose |
|---|---|
| **React 19** | User interface development |
| **JavaScript (JSX)** | Application logic and UI components |
| **Vite 8** | Development server and production build |
| **React Router 7** | Client-side routing and navigation |
| **Tailwind CSS 3** | Utility-first styling |
| **PostCSS** | CSS processing (configured in `postcss.config.js`) |
| **Framer Motion** | UI animations and transitions |
| **Lucide React** | Icons |

### Backend

| Technology | Purpose |
|---|---|
| **Java 21** | Programming language and runtime |
| **Spring Boot 4.1.2** | Application framework |
| **Spring Web MVC** | REST controllers and HTTP handling |
| **Spring Data JPA** | Repository-based data access |
| **Hibernate** | ORM and schema validation |
| **Maven Wrapper** | Build tooling without a separate Maven installation |

### Database

| Technology | Purpose |
|---|---|
| **MySQL** | Relational database |
| **MySQL Connector/J** | JDBC driver for MySQL |
| **Flyway** | Versioned database migrations |

### Security

| Technology | Purpose |
|---|---|
| **Spring Security** | Authentication, session security and CSRF protection |
| **HTTP sessions** | Server-side authentication state (`JSESSIONID` cookie) |
| **BCrypt** | Password hashing |
| **CSRF tokens** | `XSRF-TOKEN` cookie and `X-XSRF-TOKEN` request header |

### Development tools

| Tool | Purpose |
|---|---|
| **Git and GitHub** | Version control and repository hosting |
| **npm** | Frontend dependency management |
| **ESLint** | Frontend linting (`npm run lint`) |
| **Maven Wrapper** | Backend build and verification (`mvnw`, `mvnw.cmd`) |
| **Docker** | Containerized backend build |

### Deployment infrastructure

| Platform | Purpose |
|---|---|
| **Cloudflare Pages** | Frontend hosting |
| **Cloudflare Pages Functions** | Same-origin `/api/*` reverse proxy |
| **Railway** | Production backend hosting |
| **Railway MySQL** | Production database |

---

## 5. Application Architecture

### System overview

```mermaid
flowchart TB
    Browser["User browser"]
    Frontend["React frontend"]
    Backend["Spring Boot REST API"]
    ORM["Spring Data JPA / Hibernate"]
    Database[("MySQL database")]

    Browser --> Frontend
    Frontend --> Backend
    Backend --> ORM
    ORM --> Database
```

### Frontend architecture

The frontend is a single-page React application. `main.jsx` boots the app, `App.jsx` defines the routes and route protection, and all backend communication goes through one API client.

| Location | Role |
|---|---|
| `Frontend/src/main.jsx` | React application entry point |
| `Frontend/src/App.jsx` | Application routes and route protection |
| `Frontend/src/pages/` | Route-level application pages |
| `Frontend/src/Layouts/` | Shared application layouts |
| `Frontend/src/components/` | Reusable UI components, including `authenticated/` components |
| `Frontend/src/context/` | Shared application state |
| `Frontend/src/data/` | Frontend-managed static content |
| `Frontend/src/services/api.js` | Centralized API communication through `apiRequest()` |

### Backend architecture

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

### Local development architecture

```mermaid
flowchart TB
    Browser["User browser"]
    Vite["React + Vite<br/>localhost:5173"]
    Proxy["Vite development proxy<br/>Frontend/vite.config.js"]
    Spring["Spring Boot backend<br/>127.0.0.1:8080"]
    MySQL[("Local MySQL<br/>serenity_db")]

    Browser --> Vite
    Vite -->|"/api/* requests"| Proxy
    Proxy --> Spring
    Spring --> MySQL
```

### Production architecture

```mermaid
flowchart TB
    Browser["User browser"]

    subgraph CF["Cloudflare"]
        Pages["Cloudflare Pages<br/>React frontend"]
        Fn["Cloudflare Pages Function<br/>Frontend/functions/api/[[path]].js"]
        Routes["Frontend/public/_routes.json<br/>Functions route configuration"]
    end

    subgraph RW["Railway"]
        API["Spring Boot backend<br/>Backend/Dockerfile"]
        Sec["Spring Security"]
        Svc["Application services"]
        JPA["Spring Data JPA / Hibernate"]
        DB[("Railway MySQL")]
    end

    Browser --> Pages
    Pages -->|"/api/*"| Fn
    Routes -.-> Fn
    Fn --> API
    API --> Sec
    Sec --> Svc
    Svc --> JPA
    JPA --> DB
```

### API request lifecycle

The sequence below shows a production request. Locally, the Vite proxy takes the place of the Cloudflare Pages Function.

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Cloudflare Pages Function
    participant S as Spring Boot with Spring Security
    participant D as MySQL

    B->>F: Same-origin /api/* request with cookies
    F->>S: Forwards request to BACKEND_ORIGIN
    S->>S: Spring Security processes session and CSRF protection
    S->>D: Spring Data JPA / Hibernate query
    D-->>S: Data
    S-->>F: JSON response
    F-->>B: Response
```

### Authentication and CSRF flow

Serenity uses **server-side HTTP session authentication, not JWT**. The frontend initializes CSRF protection, then sends the token with every state-changing request.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Spring Boot with Spring Security

    B->>S: GET /api/auth/csrf
    S-->>B: Initializes CSRF protection and sets XSRF-TOKEN cookie
    B->>B: Reads XSRF-TOKEN cookie
    B->>S: POST /api/auth/login with X-XSRF-TOKEN header
    S-->>B: Authenticated session with JSESSIONID cookie
    B->>S: GET /api/auth/me with session cookie
    S-->>B: Current user
```

| Security detail | Behavior |
|---|---|
| Session cookie | `JSESSIONID`, **HttpOnly** |
| CSRF cookie | `XSRF-TOKEN`, intentionally readable by JavaScript |
| CSRF header | `X-XSRF-TOKEN` |
| State-changing requests | Require CSRF protection, including `POST /api/auth/register` and `POST /api/auth/login` |
| Browser credentials | Sent with API requests by the frontend API client |
| Password storage | BCrypt hashing |

### Deployment architecture

The production topology is shown in the diagram above and described in [Deployment](#12-deployment).

---

## 6. Technical Highlights

### Backend

- **Layered architecture:** dedicated `controller`, `service`, `repository` and `entity` packages, with `dto`, `enums`, `converter`, `config` and `exception` packages for supporting concerns.
- **REST API:** Spring Web MVC controllers exposing 13 endpoints.
- **Session-based authentication:** Spring Security with `HttpSessionSecurityContextRepository` and the `IF_REQUIRED` session creation policy.
- **CSRF protection:** `XSRF-TOKEN` cookie and `X-XSRF-TOKEN` header, covering publicly accessible state-changing endpoints as well.
- **Password hashing:** BCrypt.
- **JPA and Hibernate mapping:** entities for users, mood entries and testimonials, with JPA attribute converters in the `converter` package.
- **Flyway migrations:** versioned SQL migrations applied automatically at startup, with Hibernate set to `validate` so it never changes the schema.
- **Containerized build:** multi-stage Docker build with a non-root runtime user.

### Frontend

- **Centralized API client:** `apiRequest()` in `src/services/api.js` uses relative `/api/*` paths and handles JSON data.
- **CSRF handling in the client:** initializes CSRF protection before state-changing requests, reads the `XSRF-TOKEN` cookie and sends the `X-XSRF-TOKEN` header.
- **Route protection:** routes and protection logic live in `App.jsx`.
- **Same-origin API design:** a Vite proxy locally and a Cloudflare Pages Function in production avoid hardcoding a backend URL.
- **Animation and styling:** Framer Motion for transitions and Tailwind CSS for utility-first styling.

---

## 7. API Documentation

### Base URLs

| Environment | Base URL | Notes |
|---|---|---|
| Backend, run directly | `http://localhost:8080` | Spring Boot on the configured `PORT` |
| Local frontend | `http://localhost:5173/api/*` | Vite proxies to `http://127.0.0.1:8080` |
| Production | Same-origin `/api/*` on the frontend origin | Forwarded by a Cloudflare Pages Function to the Railway backend |

### Endpoint reference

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

### Access levels

| Access | Meaning |
|---|---|
| **Public** | No login required |
| **Authenticated** | Requires a valid session (`JSESSIONID` cookie) |
| **+ CSRF** | Requires the `X-XSRF-TOKEN` header. This applies to state-changing requests, **including public ones** such as register and login |

### Example: health check

```text
GET http://localhost:8080/api/health
```

Illustrative response:

```json
{
  "status": "UP",
  "application": "Serenity"
}
```

> [!NOTE]
> Request and response bodies for the other endpoints are defined by the DTO classes in `Backend/src/main/java/com/serenity/dto/`. Controllers are in `Backend/src/main/java/com/serenity/controller/`.

---

## 8. Database Design

### Overview

Serenity stores its data in **MySQL**. The schema is created and evolved by **Flyway** migrations, and Hibernate only **validates** it against the entity mappings.

| Item | Location |
|---|---|
| JPA entities | `Backend/src/main/java/com/serenity/entity/` |
| Repository interfaces | `Backend/src/main/java/com/serenity/repository/` |
| Flyway migrations | `Backend/src/main/resources/db/migration/` |

### Core entities

| Entity | Responsibility |
|---|---|
| `User` | Registered user information |
| `MoodEntry` | Selected mood, optional journal note and recording timestamp |
| `Testimonial` | User ratings, feedback and moderation status |

The authoritative definition of tables, columns, data types, keys and constraints is the set of SQL files in the migration directory.

### Flyway and Hibernate responsibilities

| Tool | Responsibility |
|---|---|
| **Flyway** | Applies pending SQL migrations automatically when the application starts |
| **Hibernate** | Validates the schema against entity mappings; it does not generate or modify tables |

```properties
spring.jpa.hibernate.ddl-auto=validate
```

### Tables not integrated into the backend

> [!IMPORTANT]
> A `breathing_sessions` table exists in the Flyway migration history, but it is **not** integrated into a corresponding JPA entity, repository or REST API. Guided breathing in the frontend does not store data in it.

> [!WARNING]
> **Production Migration Safety:** Never modify Flyway migrations that have already been applied to production. Create new migrations for future schema changes.

---

## 9. Project Structure

```text
serenity-wellness-app/
├── Backend/
│   ├── .mvn/
│   │   └── wrapper/                  Maven Wrapper configuration
│   │
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/serenity/
│   │   │   │   ├── config/           Security and password configuration
│   │   │   │   ├── controller/       REST API controllers
│   │   │   │   ├── converter/        JPA attribute converters
│   │   │   │   ├── demo/             Optional repository demo runner
│   │   │   │   ├── dto/              API request and response objects
│   │   │   │   ├── entity/           JPA entities
│   │   │   │   ├── enums/            Application enumerations
│   │   │   │   ├── exception/        Exception handling
│   │   │   │   ├── repository/       Spring Data JPA repositories
│   │   │   │   ├── service/          Business logic
│   │   │   │   └── SerenityBackendApplication.java
│   │   │   │
│   │   │   └── resources/
│   │   │       ├── db/migration/     Flyway SQL migrations
│   │   │       └── application.properties
│   │   │
│   │   └── test/
│   │       └── java/com/serenity/
│   │           └── SerenityBackendApplicationTests.java
│   │
│   ├── Dockerfile
│   ├── pom.xml
│   ├── mvnw
│   ├── mvnw.cmd
│   └── README.md
│
├── Frontend/
│   ├── functions/
│   │   └── api/
│   │       └── [[path]].js           Cloudflare API reverse proxy
│   │
│   ├── public/
│   │   ├── _routes.json              Cloudflare Functions route configuration
│   │   └── static assets
│   │
│   ├── src/
│   │   ├── Layouts/                  Shared application layouts
│   │   ├── assets/                   Imported frontend assets
│   │   ├── components/               Reusable UI components
│   │   │   └── authenticated/        Components for authenticated pages
│   │   ├── context/                  Shared application state
│   │   ├── data/                     Frontend-managed static content
│   │   ├── pages/                    Route-level application pages
│   │   ├── services/
│   │   │   └── api.js                Centralized API communication
│   │   ├── App.jsx                   Application routes and route protection
│   │   ├── main.jsx                  React application entry point
│   │   └── index.css                 Global styles
│   │
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── README.md
│
├── docs/
│   ├── architecture/                 Architecture diagrams
│   ├── database/                     Database documentation
│   ├── project_structure/            Project structure documentation
│   └── screenshots/
│       ├── desktop/                  Desktop screenshots
│       └── mobile/                   Mobile screenshots
│
└── README.md
```

Generated folders such as `node_modules/`, `target/` and `dist/` are not shown.

> [!TIP]
> Each application has its own README with more detail: [Backend README](Backend/README.md) and [Frontend README](Frontend/README.md).

---

## 10. Getting Started

### Prerequisites

> [!IMPORTANT]
> Install the following before you begin.

| Requirement | Version |
|---|---|
| **Java (JDK)** | 21 |
| **Node.js** | 20.19+ or 22.12+ |
| **npm** | Included with Node.js |
| **MySQL** | Running locally |
| **Git** | Any recent version |

Maven does not need to be installed separately. The repository includes the Maven Wrapper.

### 1. Clone the repository

```bash
git clone https://github.com/pratikp3280/serenity-wellness-app.git
cd serenity-wellness-app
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

### 3. Configure the backend environment

The backend reads its settings from environment variables.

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
> Environment variables set this way apply **only to the current terminal session**. Local development uses plain HTTP, so `SECURE_COOKIES` is `false`; production serves HTTPS and uses secure cookies.

### 4. Run the backend

From the repository root:

**Windows PowerShell**

```powershell
cd Backend
.\mvnw.cmd spring-boot:run
```

**macOS / Linux**

```bash
cd Backend
./mvnw spring-boot:run
```

Flyway applies the database migrations automatically at startup. The backend runs at `http://localhost:8080`.

### 5. Verify the backend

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

### 6. Install and run the frontend

Open a **second terminal** at the repository root:

```bash
cd Frontend
npm ci
npm run dev -- --strictPort
```

### 7. Open the application

| Service | URL |
|---|---|
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:8080` |
| Backend health check | `http://localhost:8080/api/health` |

### Local API proxy

The frontend calls relative `/api/*` paths. During local development, Vite (configured in `Frontend/vite.config.js`) forwards them to `http://127.0.0.1:8080`, so no backend URL is hardcoded into the application. Keep `PORT` at `8080` for this to work.

### Troubleshooting

| Problem | What to check |
|---|---|
| `npm run dev -- --strictPort` exits because the port is in use | Another process is using port `5173`. Stop it, because `--strictPort` makes Vite exit instead of choosing another port |
| `npm ci` or Vite fails | Run `node --version` and confirm Node.js is `20.19+` or `22.12+` |
| Frontend loads but API calls fail | Confirm the backend is running and `PORT` is `8080`, the target of the Vite proxy |
| Backend cannot connect to the database | Confirm MySQL is running and that the variables from step 3 are set in **the same terminal** that runs the backend |
| Variables seem to be ignored | Environment variables apply to the current terminal session only. Set them again in new terminals |
| Cookies behave unexpectedly locally | Confirm `SECURE_COOKIES` is `false` for local HTTP development |

---

## 11. Testing and Verification

> [!NOTE]
> No commands were executed while preparing this README, and no test results are claimed here. The table lists the available checks and what each covers.

### Available checks

| Check | Command | Directory | Covers |
|---|---|---|---|
| Backend verification | `./mvnw clean verify` (macOS / Linux) or `.\mvnw.cmd clean verify` (PowerShell) | `Backend/` | Cleans previous output, compiles, runs the available tests and verifies the build |
| Frontend production build | `npm run build` | `Frontend/` | Builds the application into `dist/`; does **not** run ESLint |
| Frontend linting | `npm run lint` | `Frontend/` | ESLint checks |
| Frontend preview | `npm run preview` | `Frontend/` | Serves the production build locally |

### Current test coverage

- **Backend:** the automated suite contains a Spring Boot **context-load test** (`SerenityBackendApplicationTests.java`). It confirms that the application context initializes, but it does **not** cover controllers, services or database integration.
- **Frontend:** no automated test script is currently listed. ESLint is configured, and existing lint findings are being addressed as part of ongoing maintenance.

### Manual verification

- [ ] `GET /api/health` returns `UP` for the `Serenity` application.
- [ ] The frontend loads at `http://localhost:5173`.
- [ ] Registration and login succeed, and `GET /api/auth/me` returns the current user afterward.
- [ ] A mood check-in appears in Mood History and is reflected in Analytics.
- [ ] A testimonial can be submitted and retrieved through `GET /api/testimonials/me`.
- [ ] In a deployed environment, `/api/health` is reachable on the frontend's own origin through the Cloudflare Pages Function.

### Recommended tests not yet implemented

- Controller tests for the REST endpoints and their security requirements.
- Service-level tests for business logic and analytics.
- Database integration tests against a MySQL instance.
- Automated frontend tests.

---

## 12. Deployment

### Production topology

| Component | Platform | Role |
|---|---|---|
| Source code | GitHub | Version control for the `Frontend/` and `Backend/` applications |
| React frontend | Cloudflare Pages | Serves the production build (`dist/`) |
| API proxy | Cloudflare Pages Functions | `Frontend/functions/api/[[path]].js` forwards `/api/*` requests |
| Backend | Railway | Spring Boot application built from `Backend/Dockerfile` |
| Database | Railway MySQL | Production MySQL database |

The architecture diagram is in [Production architecture](#production-architecture).

### Same-origin API forwarding

- The browser calls `/api/*` on the frontend's own origin.
- `Frontend/public/_routes.json` holds the Cloudflare Functions route configuration.
- The function forwards requests to the backend origin set in the Cloudflare Pages environment variable `BACKEND_ORIGIN`, which **must use HTTPS**.
- Because requests stay same-origin, session cookies and CSRF protection continue to work.

### Docker build

The backend is built with `Backend/Dockerfile`:

| Detail | Description |
|---|---|
| **Build type** | Multi-stage Docker build |
| **Build stage** | Java 21 JDK |
| **Runtime stage** | Java 21 JRE |
| **Runtime user** | Non-root Linux user |
| **Tests** | The Docker build uses `-DskipTests` |

> [!IMPORTANT]
> Because the Docker build skips tests, run Maven verification (`clean verify`) separately before deploying.

### Environment variables

| Platform | Variable | Notes |
|---|---|---|
| Cloudflare Pages | `BACKEND_ORIGIN` | Backend origin used by the Pages Function. Must use HTTPS |
| Backend | `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `PORT`, `CORS_ALLOWED_ORIGINS`, `SECURE_COOKIES` | Same variables as local setup. Production uses secure cookies |

> [!WARNING]
> Production values are configured in the hosting platforms, not in the repository. Never commit credentials or secrets, and never use production database credentials locally.

### Operational considerations

- Database changes go through new Flyway migrations. Never modify a migration that has already been applied to production.
- Sessions are stored in memory, with no shared persistent session store, so they are not shared between multiple backend instances.
- Platform-specific settings, such as Cloudflare Pages build settings and Railway service configuration, are not stored in this repository.

---

## 13. Limitations and Future Improvements

### Current limitations

**Frontend-managed and illustrative content**

- Blog posts and wellness program content are maintained in frontend JavaScript data.
- Notification cards contain illustrative sample content; actual scheduled notifications are not implemented.
- Leaderboard entries use static sample data and do not represent live user rankings.
- Guided breathing and mood-based session interactions run in the browser, but completion history and reflection responses are not persisted to the backend.

**Backend and project**

- Automated test coverage is minimal; the backend suite covers application context loading only.
- A shared persistent session store is not configured; sessions are stored in memory.
- Testimonial moderation does not yet have an administrator API or dashboard.
- The `breathing_sessions` migration exists, but application-level persistence is not implemented.
- GitHub Actions CI and automated pull request checks are not yet implemented.

> [!NOTE]
> These are current implementation limitations, not backend API capabilities.

### Future improvements

The following are potential enhancements and are **not** implemented today:

- Persistent guided sessions and breathing history
- Dynamic wellness content instead of frontend-managed data
- Administrative moderation for testimonials
- A notification system
- Real leaderboard functionality
- Expanded automated testing
- Shared session management
- CI/CD automation
- Monitoring and performance improvements

---

## 14. Contributing

Contributions and bug reports are welcome.

### Contribution workflow

1. **Fork** the [repository](https://github.com/pratikp3280/serenity-wellness-app) on GitHub.
2. **Clone** your fork:

   ```bash
   git clone https://github.com/<your-username>/serenity-wellness-app.git
   cd serenity-wellness-app
   ```

3. **Create a feature branch:**

   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make your changes** and follow the guidelines below.
5. **Verify** your work (see below).
6. **Commit and push** your branch:

   ```bash
   git add .
   git commit -m "Describe your change"
   git push origin feature/your-feature-name
   ```

7. **Open a pull request** against the main repository.

### Development guidelines

- Keep the frontend and backend responsibilities separate and follow the existing package structure.
- Never commit credentials, secrets or production configuration.
- Never modify Flyway migrations that have already been applied to production; add a new migration instead.
- Update the relevant README when behavior, commands or configuration change.
- Do not document a feature as implemented unless it is.

### Verification before opening a pull request

- [ ] Backend: `./mvnw clean verify` (or `.\mvnw.cmd clean verify` on PowerShell) passes from `Backend/`
- [ ] Frontend: `npm run lint` has no new findings in `Frontend/`
- [ ] Frontend: `npm run build` succeeds in `Frontend/`
- [ ] The application runs locally and the changed behavior has been checked manually

### Reporting bugs

Open an issue in the [repository](https://github.com/pratikp3280/serenity-wellness-app/issues) with the steps to reproduce the problem, the expected and actual behavior, and your environment (operating system, Java and Node.js versions).

---

## 15. License

A license has not been specified for this project yet.

<!-- If a LICENSE file exists in the repository root, replace the line above with its name and a link, for example: [MIT License](LICENSE). Only state a license that the file actually contains. -->

---

## 16. Author

**Pratik**

Software Developer and Creator of Serenity.

- **GitHub:** [pratikp3280](https://github.com/pratikp3280)
- **Project repository:** [pratikp3280/serenity-wellness-app](https://github.com/pratikp3280/serenity-wellness-app)

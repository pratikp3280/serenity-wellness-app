# 🌿 Serenity Frontend

A React application built with Vite that provides the user interface for **mood tracking**, **personal wellness insights**, **guided activities** and other wellness experiences in the Serenity Wellness Application.

[![React 19](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-JSX-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![React Router 7](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Tailwind CSS 3](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Node.js 20.19+ or 22.12+](https://img.shields.io/badge/Node.js-20.19%2B%20%7C%2022.12%2B-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org/)

---

## ✨ Overview

The Serenity frontend is the client-side layer of the Serenity Wellness Application. It communicates with the **Spring Boot** backend (backed by **MySQL**) exclusively through **same-origin API routes**, which keeps session cookies and CSRF protection working the same way in local development and in production.

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 8 |
| Backend | Spring Boot |
| Database | MySQL |
| Production hosting | Cloudflare Pages and Cloudflare Pages Functions |
| Production backend | Railway |

---

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| **React 19** | User interface development |
| **JavaScript (JSX)** | Application logic and UI components |
| **Vite 8** | Development server and production build |
| **React Router 7** | Client-side routing and navigation |
| **Tailwind CSS 3** | Utility-first styling |
| **Framer Motion** | UI animations and transitions |
| **Lucide React** | Icons |

---

## 📋 Prerequisites

> [!IMPORTANT]
> Make sure the following are installed before you begin.

- **Node.js** `20.19+` or `22.12+`
- **npm** (included with Node.js)
- **Git**

---

## 🚀 Getting Started

### 1. Navigate to the frontend directory

From the repository root:

```bash
cd Frontend
```

### 2. Install dependencies

Install the exact dependency versions defined in `package-lock.json`:

```bash
npm ci
```

### 3. Start the development server

```bash
npm run dev -- --strictPort
```

Then open the application in your browser:

```text
http://localhost:5173
```

> [!NOTE]
> Backend-dependent functionality requires the **Spring Boot backend** and a **local MySQL database** to be running. See the Backend README for backend setup instructions.

---

## 📜 Available Scripts

Run these commands from the `Frontend/` directory.

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates an optimized production build |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs ESLint checks |

**Create a production build.** The generated files are placed in the `dist/` directory.

```bash
npm run build
```

**Preview the production build locally:**

```bash
npm run preview
```

---

## 📁 Project Structure

```text
Frontend/
├── functions/
│   └── api/
│       └── [[path]].js          Cloudflare API reverse proxy
│
├── public/
│   ├── _routes.json             Cloudflare Functions route configuration
│   └── static assets
│
├── src/
│   ├── Layouts/                 Shared application layouts
│   ├── assets/                  Imported frontend assets
│   ├── components/              Reusable UI components
│   │   └── authenticated/       Components for authenticated pages
│   ├── context/                 Shared application state
│   ├── data/                    Frontend-managed static content
│   ├── pages/                   Route-level application pages
│   ├── services/
│   │   └── api.js               Centralized API communication
│   ├── App.jsx                  Application routes and route protection
│   ├── main.jsx                 React application entry point
│   └── index.css                Global styles
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```

---

## 🧩 Main Application Areas

| Area | Description |
|---|---|
| **Homepage** | Introduces Serenity and its wellness experiences |
| **Authentication** | Registration and login pages |
| **Dashboard** | Personalized application dashboard |
| **Mood Check-in** | Lets users record their current mood and an optional note |
| **Mood History** | Displays previously recorded mood entries |
| **Analytics** | Presents mood statistics and wellness insights retrieved from the backend |
| **Account** | Displays account-related information |
| **Programs** | Presents frontend-managed wellness programs |
| **Guided Sessions** | Provides mood-based activities, timers and interactive guidance |
| **Blogs** | Displays wellness articles maintained in frontend data |

---

## 🔌 Backend API Integration

All backend communication goes through the API client in:

```text
src/services/api.js
```

It exposes a reusable `apiRequest()` function for talking to the Spring Boot backend. The frontend uses **relative API paths**, so no backend URL is hardcoded into the application:

```javascript
const API_BASE_URL = "";
```

Example routes:

```text
/api/auth/login
/api/auth/register
/api/moods
/api/analytics/overview
/api/testimonials
```

### What the API client does

| Behavior | Details |
|---|---|
| **Credentials** | Sends browser credentials with API requests |
| **CSRF initialization** | Initializes CSRF protection before state-changing requests |
| **CSRF token source** | Reads the `XSRF-TOKEN` cookie |
| **CSRF token delivery** | Sends the token in the `X-XSRF-TOKEN` request header |
| **Data format** | Handles JSON request and response data |

### How requests reach the backend

The frontend always calls `/api/*` on its own origin. What happens next depends on the environment:

```mermaid
flowchart TB
    subgraph LOCAL["Local development"]
        direction TB
        L1["React frontend<br/>localhost:5173"]
        L2["Vite development proxy<br/>vite.config.js"]
        L3["Spring Boot backend<br/>127.0.0.1:8080"]
        L1 -->|"/api/* requests"| L2
        L2 --> L3
    end

    subgraph PROD["Production"]
        direction TB
        P1["React frontend"]
        P2["Cloudflare Pages Function<br/>functions/api/[[path]].js"]
        P3["Route configuration<br/>public/_routes.json"]
        P4["Railway backend<br/>BACKEND_ORIGIN"]
        P1 -->|"Same-origin /api/* requests"| P2
        P3 -.->|"routes /api/* to the function"| P2
        P2 --> P4
    end
```

---

## ⚙️ Local Development API Proxy

Configured in:

```text
vite.config.js
```

During local development, Vite forwards `/api/*` requests to:

```text
http://127.0.0.1:8080
```

This lets the frontend talk to a locally running Spring Boot backend without hardcoding a backend URL into the application.

---

## ☁️ Production API Proxy

In production, API requests are handled by a **Cloudflare Pages Function**:

```text
functions/api/[[path]].js
```

Its route configuration is:

```text
public/_routes.json
```

The function forwards `/api/*` requests to the backend origin configured through this Cloudflare Pages environment variable:

```text
BACKEND_ORIGIN
```

> [!IMPORTANT]
> The configured backend origin **must use HTTPS**.

This same-origin API design supports Serenity's **session cookies** and **CSRF protection**.

---

## ⚠️ Current Frontend Data Limitations

Some frontend experiences are not yet backed by persistent application data:

- **Blog posts and wellness programs:** content is maintained in frontend JavaScript data.
- **Notifications:** notification cards contain illustrative sample content; actual scheduled notifications are not implemented.
- **Leaderboard:** entries use static sample data and do not represent live user rankings.
- **Guided sessions:** breathing and mood-based session interactions run in the browser, but completion history and reflection responses are not persisted to the backend.

> [!NOTE]
> These are current implementation limitations, not backend API capabilities.

---

## 🧪 Code Quality

ESLint is configured for the frontend:

```bash
npm run lint
```

Existing lint findings are being addressed as part of ongoing project maintenance.

Verify the production build with:

```bash
npm run build
```

> [!NOTE]
> The build command does **not** automatically run ESLint. Run `npm run lint` separately.

---

## 📚 Related Documentation

- **Main Serenity README:** complete application overview, architecture, database design, screenshots, local setup and deployment instructions.
- **Backend README:** backend-specific setup and API details.
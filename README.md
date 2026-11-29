# Secret Santa

**A web app that randomly assigns Secret Santa gift pairs among employees, with a Spring Boot REST API, PostgreSQL and a React + TypeScript frontend.**

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-migrations-CC0200?logo=flyway&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)

_Technical interview task for Ping (ping.ba), built solo in February 2025._

## About

Employees register and log in. An admin generates the Secret Santa assignments with one click. After that, each employee sees only the person they are buying a gift for. The admin dashboard lists all pairs and any employees who are not yet part of a pair. The backend is a stateless, JWT-secured Spring Boot API on PostgreSQL. The frontend is a React single-page app.

## Features

**Employee**
- Register with name, surname, username and password
- Log in and see the name of your assigned gift receiver
- See a "no receiver assigned yet" message before pairs are generated

**Admin**
- Generate random pairs for all registered employees. Running it again replaces the previous pairs.
- View every giver → receiver pair
- View employees without a pair (for example, people who registered after the last generation)

**API**
- Swagger UI at `/swagger-ui.html`

## Screenshots

| Admin dashboard | Employee home |
| --- | --- |
| ![Admin dashboard](screenshots/dashboard.png) | ![Employee home with an assigned receiver](screenshots/home-assigned.png) |

More screenshots are in [`screenshots/`](screenshots). Use-case, activity and ER diagrams are in [`diagrams/`](diagrams).

## Highlights

- **Stateless JWT security.** A custom `OncePerRequestFilter` validates the `Bearer` token on each request (jjwt 0.12, HMAC key from configuration). Passwords are hashed with BCrypt. Endpoints are protected with method-level `@PreAuthorize` checks for the `ADMIN` and `EMPLOYEE` roles.
- **Role-aware frontend.** The token carries the user's role, which the React app reads to show the admin dashboard link and to guard the `/dashboard` route. The server still enforces access on every call.
- **Schema owned by migrations.** Flyway creates the tables. Hibernate runs with `ddl-auto: validate`, so the app refuses to start if the entities and the schema drift apart.
- **Rules enforced in the database.** The `pair` table has a `UNIQUE (giver_id, receiver_id)` constraint and a `CHECK (giver_id != receiver_id)` constraint, so nobody can be paired with themselves.
- **No secrets in the repo.** Database URL, credentials and the JWT key are read from environment variables in `application.yml`.
- **React data layer.** Redux Toolkit holds the auth state. TanStack Query hooks (`useGeneratePairs`, `useGetAllPairs`, `useReceiver`...) handle server state. Forms use React Hook Form.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.4 (Web, Data JPA, Security), Lombok |
| Auth | Spring Security, jjwt 0.12.6, BCrypt |
| Database | PostgreSQL, Flyway, Hibernate |
| API docs | springdoc-openapi 2.6 (Swagger UI) |
| Frontend | React 19, TypeScript 5.7, Vite 6, React Router 7, Redux Toolkit, TanStack Query 5, React Hook Form, React Bootstrap, Axios |
| Build | Maven (wrapper included), npm |

## Project structure

```
.
├── src/main/java/com/ping/secretsanta/
│   ├── core/
│   │   ├── models/          # JPA entities: Employee (implements UserDetails), Pair, UserType enum
│   │   ├── repositories/    # Spring Data JPA repositories
│   │   └── services/        # auth, JWT, pair generation and lookup
│   └── rest/
│       ├── controllers/     # /api/auth, /api/secret-santa (admin), /api/pairs (employee)
│       ├── dto/             # request/response objects
│       ├── filters/         # JWT authentication filter
│       └── config/          # security, CORS, OpenAPI
├── src/main/resources/
│   ├── application.yml      # reads DB and JWT settings from env vars
│   ├── db/migration/        # Flyway SQL migrations
│   └── static/ui/secret-santa-ui/   # React + Vite frontend
├── diagrams/                # use-case, activity and ER diagrams
└── screenshots/
```

## Getting started

### Prerequisites

- Java 17+
- Maven 3.9+ (optional: the included wrapper can download it)
- Node.js 18+ and npm
- PostgreSQL

### 1. Create the database

```sh
createdb secret_santa
```

### 2. Set environment variables

The JWT key must be Base64-encoded and at least 256 bits long. You can generate one with `openssl rand -base64 32`.

```sh
export DB_URL=jdbc:postgresql://localhost:5432/secret_santa
export DB_USERNAME=<your_db_user>
export DB_PASSWORD=<your_db_password>
export JWT_SECRET=<base64_encoded_secret>
```

### 3. Run the backend

```sh
mvn spring-boot:run        # or, without a local Maven install: sh mvnw spring-boot:run
```

Flyway creates the tables on first start. The API runs on `http://localhost:8080`, and Swagger UI is at `http://localhost:8080/swagger-ui.html`.

### 4. Run the frontend

```sh
cd src/main/resources/static/ui/secret-santa-ui
npm install
npm run dev
```

Open `http://localhost:5173`. The API URL is set in `src/constants.ts`, and the backend's CORS rules allow ports 5173 and 5174.

### 5. Create an admin

Registration always creates an `EMPLOYEE`. To get an admin, register a user in the app, then promote it in the database and log in again:

```sql
UPDATE employee SET role = 'ADMIN' WHERE username = '<your_username>';
```

## Author

**Edin Bajrić**: [GitHub](https://github.com/edin-bajric)

# KPI Entreprise - Project Overview

This project is a full-stack application for managing and visualizing Key Performance Indicators (KPIs) for an enterprise. It consists of a Java Spring Boot backend and an Angular frontend.

## 🏗️ Architecture

The project is structured as a monorepo with two main directories:
- `backend/`: Spring Boot application providing a REST API.
- `frontend/`: Angular application for the user interface.

### Tech Stack
- **Backend:**
  - Java 21
  - Spring Boot 4.0.6 (Spring Security, JPA, Web MVC)
  - OAuth2 Resource Server (JWT)
  - MySQL (Production/Dev) & H2 (Testing)
  - Lombok
  - Maven
- **Frontend:**
  - Angular 21
  - TypeScript
  - Vitest (Testing)
  - Prettier (Formatting)
  - NPM

## 🚀 Building and Running

### Backend
Navigate to the `backend/` directory:
- **Run the application:** `./mvnw spring-boot:run`
- **Build the project:** `./mvnw clean install`
- **Run tests:** `./mvnw test`
- **Configuration:** The backend uses a `.env` file at the root of the backend directory for externalized configuration (via `AppConfig.java`).

### Frontend
Navigate to the `frontend/` directory:
- **Run the development server:** `npm start` (Runs on `http://localhost:4200`)
- **Build the project:** `npm run build`
- **Run tests:** `npm test`
- **Linting/Formatting:** `npm run prettier` (if configured)

## 🛠️ Development Conventions

### Backend
- **Architecture:** Follow the standard Controller -> Service -> Repository -> Model pattern.
- **Security:** CSRF is disabled, and session management is stateless (JWT). Public routes include `/auth`, `/auth/register`, and `/auth/login`. All other requests require authentication.
- **CORS:** Configured in `WebConfig.java` to allow requests from `http://localhost:4200/`.
- **Lombok:** Use Lombok annotations (`@Data`, `@Getter`, `@Setter`, `@Builder`, etc.) to reduce boilerplate code.

### Frontend
- **Standalone Components:** The application uses Angular standalone components as per the latest conventions.
- **Testing:** Vitest is used for unit testing.
- **Styling:** SCSS is used for styling.

## 📝 Important Notes
- The project currently has infrastructure and security configurations set up but lacks business logic implementation (controllers, services, and models are currently empty).
- Ensure a `.env` file is present in the `backend/` directory if you need to override default properties.

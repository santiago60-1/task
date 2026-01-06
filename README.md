# Task Management System

## Description
This is a full-stack application for managing tasks and users, featuring a robust backend suitable for enterprise-grade scalability and a lightweight, fast frontend.
The backend is built with **Java 17** and **Spring Boot**, following **Hexagonal Architecture (Ports and Adapters)** principles to ensure separation of concerns and maintainability. It uses **PostgreSQL** for persistence and **Spring Security** with **JWT** for authentication.
The frontend is built with **Vite** and **Vanilla JavaScript**, providing a fast and responsive user experience.

## Technologies

### Backend
*   **Java 17**
*   **Spring Boot 3.x**
*   **Spring Data JPA** (Hibernate)
*   **Spring Security** (JWT Authentication)
*   **PostgreSQL** (Database)
*   **Flyway** (Database Migrations)
*   **SpringDoc OpenAPI** (Swagger UI)
*   **Lombok**
*   **Maven** (Dependency Management)

### Frontend
*   **Vite**
*   **JavaScript (Vanilla)**
*   **HTML5 / CSS3**

## Prerequisites
*   **JDK 17** or higher
*   **Node.js** (v18+ recommended)
*   **Maven 3.x**
*   **PostgreSQL** (running locally or remotely)
*   Database named `assement` created (or update `application.yaml`)

## Installation and Configuration

### 1. Clone the repository
```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Backend Setup (`task` directory)
1.  Navigate to the backend directory:
    ```bash
    cd task
    ```
2.  Configure the database connection in `src/main/resources/application.yaml`:
    ```yaml
    spring:
      datasource:
        url: jdbc:postgresql://localhost:5433/assement
        username: YOUR_USERNAME # Default: santiago
        password: YOUR_PASSWORD # Default: Qwe.123*
    ```
    *Note: The default port is configured to `5433`. Change it if your PostgreSQL runs on 5432.*

3.  Build the project:
    ```bash
    mvn clean install
    ```

4.  Run the application:
    ```bash
    mvn spring-boot:run
    ```
    The backend will start on port `8080` (default).

### 3. Frontend Setup (`front-back` directory)
1.  Navigate to the frontend directory:
    ```bash
    cd ../front-back
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Run the development server:
    ```bash
    npm run dev
    ```
    The frontend will typically run on `http://localhost:5173`.

## Project Structure

### Backend (`task/src/main/java/projects/task`)
The backend follows a **Hexagonal Architecture**:
*   **domain**: Contains the core business logic and entities.
    *   `model`: Domain entities (e.g., User, Task).
    *   `exception`: Domain-specific exceptions.
*   **application**: Contains the use cases and logic orchestration.
    *   `port`: Interfaces (Ports) for Input (Services) and Output (Repositories).
    *   `service`: Implementation of business logic services.
*   **infraestructure**: Contains the implementation of adapters.
    *   `adapter`:
        *   **in**: Web controllers (REST API endpoints).
        *   **out**: Persistence implementations (JPA Repositories).
    *   `config`: Configuration classes (e.g., OpenAPI, Beans).
    *   `security`: Security configuration (JWT filters, SecurityConfig).

### Frontend (`front-back/src`)
*   `src/`: Contains the JavaScript logic and assets.
*   `public/`: Static assets.
*   `index.html`: Entry point.

## Implementation Details

### Domain Layer
Entities are defined in the `domain.model` package. They represent the core data structures of the application, such as Users and Tasks. Validation logic is often included here or in the application service layer.

### Application Layer
The `application` package defines the *ports* (interfaces) that strictly decouple the core logic from external frameworks. The `service` package implements these ports to perform operations like user registration, authentication, and task management.

### Infrastructure Layer (Adapters)
*   **Controllers (`infraestructure.adapter.in`)**: Expose REST endpoints to the outside world.
*   **Repositories (`infraestructure.adapter.out`)**: Implement the persistence ports to talk to the PostgreSQL database using Spring Data JPA.
*   **Security**: Implements JWT-based stateless authentication.

## Usage
1.  **Access the Application**: Open your browser and go to the frontend URL (e.g., `http://localhost:5173`).
2.  **API Documentation**: Access the Swagger UI to view and test backend endpoints:
    `http://localhost:8080/swagger-ui.html`
3.  **Authentication**: Register a new user and login to receive a JWT token, which is required for accessing protected resources.

## Authorship
Developed by Santiago.
Implemented using Java best practices, Hexagonal Architecture, and modern frontend tooling.
# task

# Employee Management System – Java Spring Boot REST API
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Backend-brightgreen)

A robust and scalable **Employee Management REST API** built using **Java 21, Spring Boot, Spring Data JPA, Hibernate, and MySQL**.

The application provides a structured backend solution for managing employee records through RESTful endpoints. It follows a clean layered architecture and incorporates industry-standard backend development practices, including DTO-based data handling, input validation, centralized exception handling, pagination, sorting, and dynamic search.

## Key Features

- **CRUD Operations:** Create, retrieve, update, and delete employee records.
- **Pagination & Sorting:** Retrieve employee records efficiently using configurable page numbers, page sizes, sorting fields, and sort directions.
- **Dynamic Search:** Perform case-insensitive searches by department and partial first or last names.
- **Input Validation:** Validate incoming requests using Jakarta Bean Validation.
- **Centralized Exception Handling:** Handle application errors using `@RestControllerAdvice` with consistent JSON responses.
- **Email Uniqueness:** Prevent duplicate email addresses during employee creation and updates.
- **DTO-Based Architecture:** Separate API request/response objects from database entities.
- **Environment-Based Configuration:** Keep database credentials outside the source code.
- **API Documentation:** Document REST endpoints and request/response examples using Postman.
- **API Testing:** Test successful requests, validation failures, and edge cases using Postman.

## Tech Stack

| Category | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot |
| REST API | Spring Web |
| ORM | Hibernate |
| Data Access | Spring Data JPA |
| Database | MySQL 8.x |
| Validation | Jakarta Bean Validation |
| Build Tool | Maven |
| API Testing | Postman |
| Version Control | Git & GitHub |

## Project Architecture

The application follows a layered architecture to maintain separation of concerns and improve maintainability.

```text
src/main/java/com/ems/employee_management_system/
│
├── controller/
│   └── EmployeeController.java
│
├── service/
│   └── EmployeeService.java
│
├── repository/
│   └── EmployeeRepository.java
│
├── entity/
│   └── Employee.java
│
├── dto/
│   ├── EmployeeRequestDTO.java
│   └── EmployeeResponseDTO.java
│
├── exception/
│   ├── ResourceNotFoundException.java
│   ├── DuplicateEmailException.java
│   └── GlobalExceptionHandler.java
│
└── config/
    └── Application configuration
```

## REST API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Create an employee |
| GET | `/api/employees` | Retrieve all employees |
| GET | `/api/employees/{id}` | Retrieve employee by ID |
| PUT | `/api/employees/{id}` | Update employee details |
| DELETE | `/api/employees/{id}` | Delete an employee |
| GET | `/api/employees/search` | Search employee records |

### Pagination & Sorting

Example request:

```http
GET /api/employees?page=0&size=10&sortBy=firstName&sortDir=asc
```

### Search

Example request:

```http
GET /api/employees/search?keyword=john
```

*Adjust the example search parameters to match the implemented API.*

## Postman API Documentation

The API is documented and tested using Postman. The documentation includes endpoint details, request parameters, sample payloads, and response examples.

**Explore the complete API documentation:**

[View Employee Management System – Postman Documentation](https://sriramrajsatapathi2004-3100810.postman.co/workspace/1bdb58f7-2158-47ec-bbe9-de854b34fb58/documentation/60839407-77c21b6a-906e-4667-a6e1-2e88cdb513ea)

### API Documentation Preview

![Employee Management System Postman API Documentation](assets/postman-api-documentation.png)

## Exception Handling

The application provides structured error responses using centralized exception handling.

| Status Code | Description |
|---|---|
| 400 | Bad Request – Invalid input or validation failure |
| 404 | Not Found – Employee record does not exist |
| 409 | Conflict – Duplicate email address |
| 500 | Internal Server Error – Unexpected server error |

## Database Configuration

Database credentials are configured using environment variables to avoid exposing sensitive information.

Example `application.properties`:

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Create the MySQL database:

```sql
CREATE DATABASE employee_management;
```

## Getting Started

### Prerequisites

- Java 21
- MySQL 8.x
- Maven
- Postman (for API testing)

### 1. Clone the Repository

```bash
git clone https://github.com/bitbysriram/employee-management-system.git
```

### 2. Navigate to the Project

```bash
cd employee-management-system
```

### 3. Configure Database Credentials

Set the following environment variables:

```text
DB_URL=jdbc:mysql://localhost:3306/employee_management
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### 4. Run the Application

**Windows:**

```bash
mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

### 5. Access the API

Once the application starts:

```text
http://localhost:8080/api/employees
```

Use Postman to send requests and interact with the API.

## Future Enhancements

- JWT-based authentication using Spring Security.
- Role-based access control.
- Swagger / OpenAPI integration.
- Docker containerization.
- Unit and integration testing using JUnit and Mockito.
- CI/CD pipeline integration.

## Author

**Sriram Satapathi**

- GitHub: [@bitbysriram](https://github.com/bitbysriram)

---

If you find this project useful, consider giving the repository a star!

# Employee Management System

A fullstack project with Spring Boot microservices, Angular frontend, MySQL, Hibernate and Basic Spring Security.

---

## Tech Stack
- **Frontend**: Angular 17
- **Backend**: Spring Boot 3.2 (2 Microservices)
- **Security**: Basic Spring Security (InMemory Users)
- **ORM**: Hibernate (via Spring Data JPA)
- **Database**: MySQL (2 separate databases)

---

## Project Structure

```
employee-management/
├── employee-service/     → Spring Boot (port 8081) → employee_db
├── department-service/   → Spring Boot (port 8082) → department_db
└── frontend/             → Angular (port 4200)
```

---

## Setup Instructions

### Step 1 — MySQL Setup
Open MySQL and run:
```sql
CREATE DATABASE employee_db;
CREATE DATABASE department_db;
```
Hibernate will auto-create the tables when you run the services.

### Step 2 — Update Passwords
In both services, open `src/main/resources/application.properties` and update:
```properties
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

### Step 3 — Run Employee Service
```bash
cd employee-service
./mvnw spring-boot:run
# Starts on http://localhost:8081
```

### Step 4 — Run Department Service
```bash
cd department-service
./mvnw spring-boot:run
# Starts on http://localhost:8082
```

### Step 5 — Run Angular Frontend
```bash
cd frontend
npm install
ng serve
# Open http://localhost:4200
```

---

## Login Credentials

| Username | Password | Role  | Access             |
|----------|----------|-------|--------------------|
| admin    | admin123 | ADMIN | Full CRUD          |
| user     | user123  | USER  | Read (GET) only    |

---

## API Endpoints

### Employee Service (port 8081)
| Method | Endpoint          | Access       |
|--------|-------------------|--------------|
| GET    | /employees        | USER + ADMIN |
| GET    | /employees/{id}   | USER + ADMIN |
| POST   | /employees        | ADMIN only   |
| PUT    | /employees/{id}   | ADMIN only   |
| DELETE | /employees/{id}   | ADMIN only   |

### Department Service (port 8082)
| Method | Endpoint           | Access       |
|--------|--------------------|--------------|
| GET    | /departments       | USER + ADMIN |
| GET    | /departments/{id}  | USER + ADMIN |
| POST   | /departments       | ADMIN only   |
| PUT    | /departments/{id}  | ADMIN only   |
| DELETE | /departments/{id}  | ADMIN only   |

---

## How Basic Auth Works
1. Angular encodes credentials: `btoa("admin:admin123")`
2. `BasicAuthInterceptor` attaches header to every request: `Authorization: Basic <encoded>`
3. Spring Boot's built-in filter decodes and validates automatically
4. Role-based access enforced via `SecurityConfig`

# Student Management System – Spring Boot

This is a Student Management System built using **Java Spring Boot** and **JPA/Hibernate** with a relational database.

## Features I’ve Implemented

- Add, update, delete, and view students
- Manage courses, reviews, and passport details
- REST APIs for student, course, and passport management
- Layered architecture (Controller → Service → Repository → Entity)

## Tech Stack

- Java
- Spring Boot
- Spring Data JPA / Hibernate
- MySQL (or your DB)
- Maven

## How to Run

1. Configure database in `src/main/resources/application.properties`.
2. Run:

   ```bash
   ./mvnw spring-boot:run   # Linux/Mac
   mvnw.cmd spring-boot:run # Windows

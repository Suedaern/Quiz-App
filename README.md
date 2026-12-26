# Quiz App

REST API for creating and taking quizzes, built with **Java 17** and **Spring Boot 3**. Questions are stored by category; a quiz is generated from random questions of a category, and submitted answers are scored.

## Tech stack

Java 17 · Spring Boot 3.1 · Spring Data JPA (Hibernate) · PostgreSQL · Maven

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/question/allQuestions` | List all questions |
| `GET` | `/question/category/{category}` | List questions of a category |
| `POST` | `/question/add` | Add a question |
| `POST` | `/quiz/create?category=…&numQ=…&title=…` | Create a quiz from `numQ` random questions of a category |
| `GET` | `/quiz/get/{id}` | Get the questions of a quiz (without answers) |
| `POST` | `/quiz/submit/{id}` | Submit answers and get the score |

## How to run

1. Create a PostgreSQL database named `questiondb` on `localhost:5432`.
2. Provide the database credentials as environment variables:
   ```bash
   export DB_USERNAME=postgres
   export DB_PASSWORD=your_password
   ```
3. Start the application:
   ```bash
   cd quizapp
   ./mvnw spring-boot:run
   ```

StayBuddy - Room Booking Application
StayBuddy is a robust, full-stack room booking platform built using Java and Spring Boot. 
It provides a seamless experience for users to search for rooms and manage bookings, 
while ensuring secure access via JWT (JSON Web Tokens) and Spring Security.

🚀 Features
User Management: Secure registration and login functionality.
JWT Authentication: Stateless security using token-based authentication.
Room Management: Browse available rooms with detailed descriptions.
Booking System: Effortless room reservation and management.
Global Exception Handling: Centralized error management for a consistent API response.
RESTful API: Clean and well-documented API endpoints.

🛠️ Tech Stack
Backend: Java 17+, Spring Boot 3.x
Security: Spring Security, JWT (JSON Web Token)
Database: MySQL
ORM: Spring Data JPA / Hibernate
Documentation: Swagger / OpenAPI (via OpenApiConfig)
Tools: Maven/Gradle, IntelliJ IDEA, Postman

📂 Project Structure
The project follows a modular and clean architecture:
advices: Contains Global Exception and Response Handlers.
configs: Security, JWT, and OpenAPI configurations.
controllers: REST Controllers for Auth, Rooms, and Bookings.
entities: JPA entities representing Database tables.
filters: Custom Security filters (e.g., JwtAuthFilter).
repositories: Data access layer interfaces.
services: Business logic implementation.
DTOs: Data Transfer Objects for decoupled communication.

⚙️ Prerequisites
Before you begin, ensure you have the following installed:
JDK 17 or higher.
MySQL Server.
Maven.

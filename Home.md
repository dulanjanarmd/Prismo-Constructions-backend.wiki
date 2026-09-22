# Welcome to the Prismo Constructions backend wiki!

This backend is a robust Spring Boot REST API providing comprehensive project management capabilities for Prismo Constructions. It features secure authentication, role-based access control, and advanced data management.

## Key Features

* **Project & Task Management**: Complete CRUD operations and assignment workflows.
* **Security**: JWT-based authentication and multi-level role access (Admin, CEO, Project Manager, Client, Site Engineer).
* **Progress & Issues**: Track site progress with photos and manage issues directly from the field.
* **Documents & Approvals**: Handle file uploads (up to 50MB) and manage client approval workflows.

## Technology Stack

* **Framework**: Spring Boot 3.1.5 (Java 17)
* **Database**: MySQL 8.0+ with Hibernate / Spring Data JPA
* **Security**: Spring Security with JWT (jjwt 0.11.5)
* **Build Tool**: Maven

## Quick Start

1. Clone the repository and configure your MySQL database in `src/main/resources/application.properties`.
2. Build the project: `mvn clean install`
3. Run the application: `mvn spring-boot:run`

The API will be available at `http://localhost:8080`.

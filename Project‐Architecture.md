# Project Architecture
This page outlines the architecture and design principles behind the `Social Media Blog API` project.

## Overview
The application follows a three-layer architecture commonly used in Java backend development:
```bash
Client → Controller → Service → DAO → Database
```
Each layer has a distinct responsibility:
- Controller Layer: Handles HTTP requests and sends responses.
- Service Layer: Contains business logic and validation.
- DAO Layer: Interacts with the database using SQL and JDBC.

## Package Structure
```bash
src/
└── main/
    ├── java/
    │   ├── Controller/
    │   │   └── SocialMediaController.java
    │   ├── DAO/
    │   │   ├── AccountDAO.java
    │   │   ├── MessageDAO.java
    │   │   └── todo.md
    │   ├── Model/
    │   │   ├── Account.java
    │   │   └── Message.java
    │   ├── Service/
    │   │   ├── AccountService.java
    │   │   ├── MessageService.java
    │   │   └── todo.md
    │   ├── Util/
    │   │   └── ConnectionUtil.java
    │   └── Main.java
    └── resources/
        └── SocialMedia.sql
```

## Responsibilities by Layer
Controller Layer
- Maps HTTP endpoints using the Spark framework.
- Converts HTTP requests to Java objects.
- Returns proper HTTP status codes and response bodies.

Service Layer
- Enforces business rules (e.g., minimum password length, non-blank fields).
- Handles logic such as checking for duplicates or invalid references.
- Acts as a middleman between controller and DAO.

DAO Layer
- Performs CRUD operations on the database.
- Uses ConnectionUtil to obtain a JDBC connection.
- Maps SQL ResultSet rows to model objects.

## Database Schema
`Account` Table
```bash
account_id INTEGER PRIMARY KEY AUTO_INCREMENT,
username VARCHAR(255) UNIQUE,
password VARCHAR(255)
```
`Message` Table
```bash
message_id INTEGER PRIMARY KEY AUTO_INCREMENT,
posted_by INTEGER,
message_text VARCHAR(255),
time_posted_epoch BIGINT,
FOREIGN KEY (posted_by) REFERENCES Account(account_id)
```
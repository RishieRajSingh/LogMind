# LogMind – Development Environment Setup

This document explains how to configure the local development environment and run the LogMind application.

## 1. Technology Stack

| Technology | Version |
|---|---|
| Operating System | Windows 11 |
| Java JDK | 21.0.13 (Eclipse Temurin) |
| Maven | 3.10.3 |
| Spring Boot | 4.2.0 |
| PostgreSQL | 19.0 |
| IDE | Visual Studio Code |
| Build Tool | Maven |

## 2. Prerequisites

Install the following software:

- Java JDK 21
- Apache Maven 3.10.3
- Visual Studio Code
- PostgreSQL 19
- Git

Recommended VS Code extensions:

- Extension Pack for Java
- Spring Boot Extension Pack
- GitLens
- SQLTools

## 3. Java Installation

Install Eclipse Temurin JDK 21.

Configure the following Windows environment variables:

**JAVA_HOME**
```text
C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot
```

Add the following entry to the system PATH:

```text
%JAVA_HOME%\bin
```

Verify the installation:

```powershell
java -version
javac -version
```

Both commands should report Java 21.

## 4. Maven Installation

Install Apache Maven 3.10.3.

Configure the following environment variable:

**MAVEN_HOME**
```text
C:\Program Files\Apache\Maven
```

Add the following entry to PATH:

```text
%MAVEN_HOME%\bin
```

Verify the installation:

```powershell
mvn -version
```

Confirm that Maven is using Java 21.

## 5. Spring Boot Project Setup

Generate the project using [Spring Initializr](https://start.spring.io/).

Use the following configuration:

| Setting | Value |
|---|---|
| Project | Maven |
| Language | Java |
| Group | com.logmind |
| Artifact | logmind |
| Name | LogMind |
| Package Name | com.logmind |
| Packaging | Jar |
| Java | 21 |
| Spring Boot | 4.2.0 |

**Dependencies:**

- Spring Boot Starter Data JPA
- Spring Boot Starter Flyway
- Spring Boot Starter Validation
- Spring Boot Starter WebMVC
- Flyway PostgreSQL Database Module
- PostgreSQL Driver
- Spring Boot DevTools

Extract the project into:

```text
C:\JavaProjects\LogMind
```

Open the project folder in Visual Studio Code.

## 6. PostgreSQL Setup

Install PostgreSQL 19 and ensure that its Windows service is running.

Local database configuration:

| Property | Value |
|---|---|
| Host | localhost |
| Port | 5432 |
| Username | postgres |
| Database | logmind_db |

### Create the database

Connect to PostgreSQL using PowerShell:

```powershell
& "C:\Program Files\PostgreSQL\19\bin\psql.exe" -U postgres -h localhost -p 5432
```

Enter your PostgreSQL password when prompted.

Create the database:

```sql
CREATE DATABASE logmind_db;
```

Verify the database:

```sql
\l
```

Connect to the database:

```sql
\c logmind_db
```

### pgAdmin

pgAdmin is optional. If it encounters Windows Application Control restrictions, PostgreSQL can still be managed using the `psql` command-line tool.

## 7. Spring Boot Database Configuration

Open:

```text
src/main/resources/application.properties
```

Configure the application:

```properties
spring.application.name=logmind
server.port=8080

# PostgreSQL Configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/logmind_db
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA Configuration
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Flyway Configuration
spring.flyway.enabled=true
```

### Configure the database password

Set the database password as an environment variable in the VS Code PowerShell terminal:

```powershell
$env:DB_PASSWORD="YOUR_POSTGRES_PASSWORD"
```

Replace the placeholder with your local PostgreSQL password.

**Important:**
- Never hardcode database credentials in application properties.
- Never commit passwords or API keys to GitHub.
- Set the environment variable again when opening a new terminal session.

## 8. Flyway Configuration

Flyway manages database schema changes through version-controlled SQL migration scripts.

Create the following directory:

```text
src/main/resources/db/migration/
```

Migration files follow this naming convention:

```text
V<version>__<description>.sql
```

Example:

```text
V1__create_users.sql
V2__create_log_files.sql
V3__create_log_events.sql
```

Flyway automatically executes pending migrations when the Spring Boot application starts.

## 9. Run the Application

Navigate to the project root:

```powershell
cd C:\JavaProjects\LogMind
```

Build the project:

```powershell
mvn clean install
```

Start the Spring Boot application:

```powershell
mvn spring-boot:run
```

Application URL:

```text
http://localhost:8080
```

Verify that the application starts successfully without database connection errors.

A 404 response at the root URL is expected until a root endpoint or frontend is implemented.

## 10. Useful Maven Commands

| Command | Purpose |
|---|---|
| `mvn clean` | Remove previous build output |
| `mvn compile` | Compile application code |
| `mvn test` | Execute tests |
| `mvn clean install` | Build and install the project |
| `mvn spring-boot:run` | Start the application |
| `mvn dependency:tree` | View project dependencies |
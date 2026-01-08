# Sunnysw

Sunnysw is a Spring Boot application designed for managing solar power systems.

## Technology Stack

- **Java**: 17
- **Framework**: Spring Boot 3.3.0
- **Template Engine**: Thymeleaf
- **Persistence**: MyBatis
- **Database**: Oracle Database
- **Security**: Spring Security

## Features

- User Authentication and Authorization
- Power Plant Management
- Solar Panel Information Management
- System Monitoring

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven
- Oracle Database

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/jeonminjae19/Sunnysw.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Sunnysw
   ```
3. Build the project:
   ```bash
   mvn clean install
   ```
4. Run the application:
   ```bash
   mvn spring-boot:run
   ```

## Configuration

Configure your database connection in `src/main/resources/application.properties` (or `application.yml`).

```properties
spring.datasource.url=jdbc:oracle:thin:@localhost:1521:xe
spring.datasource.username=your_username
spring.datasource.password=your_password
```

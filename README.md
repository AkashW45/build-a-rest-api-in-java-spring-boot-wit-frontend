# Greeting Service

A simple REST API built with Spring Boot that exposes two endpoints:

- `GET /hello` — returns a JSON greeting (`{"greeting": "Hello, World!"}`)
- `GET /health` — returns a simple health check (`{"status": "ok"}`)

## Prerequisites

- Java 17 or later
- Maven 3.6+

## Build and Run

```bash
# Build the project
mvn clean package

# Run the application
java -jar target/greeting-service-0.0.1-SNAPSHOT.jar
```

The server starts on port 8000 as required.

## Platform Compliance

- Listens on TCP port 8000, bound to `0.0.0.0`
- Exposes `GET /health` at the literal path `/health` without authentication or external dependencies
- Single container with no frontend

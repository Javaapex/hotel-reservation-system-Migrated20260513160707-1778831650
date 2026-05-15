# 9646b194-ab1c-4a45-a14c-547f5e713bd6 — Microservices

This project was automatically decomposed from a monolithic application into independent microservices.

## Architecture

| Service | Port | Database | Description |
|---------|------|----------|-------------|
| api-gateway | 8080 | — | Spring Cloud Gateway with Eureka discovery |
| reservation-service | 8083 | PostgreSQL | Orchestrates the reservation lifecycle including creation, check-in, and cancellation. |
| payment-service | 8084 | PostgreSQL | Handles payment processing, refunds, and financial transaction state management. |
| notification-service | 8085 | PostgreSQL | Manages asynchronous dispatch of emails, SMS, and system alerts. |

## Quick Start

```bash
# Start all services with Docker Compose
docker-compose up --build

# Or build individually
cd <service-name>
mvn clean package -DskipTests
java -jar target/<service-name>-1.0.0-SNAPSHOT.jar
```

## Service Discovery

Eureka dashboard: http://localhost:8761

## API Gateway

All services are accessible through the API Gateway at http://localhost:8080

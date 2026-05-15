# notification-service

Manages asynchronous dispatch of emails, SMS, and system alerts.

**Port:** 8085
**Base package:** `com.notification.service`

## Components
- Controllers: None
- Services: SendNotificationCommandHandler
- Entities: NotificationEntity
- Repositories: NotificationRepository

## Build & Run
```bash
mvn clean package -DskipTests
java -jar target/notification-service-1.0.0-SNAPSHOT.jar
```
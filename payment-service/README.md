# payment-service

Handles payment processing, refunds, and financial transaction state management.

**Port:** 8084
**Base package:** `com.payment.service`

## Components
- Controllers: PaymentController
- Services: ProcessInHotelPaymentCommandHandler, ProcessOnlinePaymentCommandHandler, RefundPaymentCommandHandler, FindPaymentForReservationQueryHandler
- Entities: PaymentEntity
- Repositories: PaymentRepository

## Build & Run
```bash
mvn clean package -DskipTests
java -jar target/payment-service-1.0.0-SNAPSHOT.jar
```
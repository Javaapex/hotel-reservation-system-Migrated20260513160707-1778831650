# reservation-service

Orchestrates the reservation lifecycle including creation, check-in, and cancellation.

**Port:** 8083
**Base package:** `com.reservation.service`

## Components
- Controllers: ReservationController
- Services: CancelReservationCommandHandler, CheckInReservationCommandHandler, CheckOutReservationCommandHandler, CreateReservationCommandHandler, RollbackReservationCommandHandler, FindReservationsOfCustomerQueryHandler, FindReservationsOfUserQueryHandler, ConfirmationCodeGenerationService, PriceCalculationService, ReservationAvailabilityService, ReservationCodeGenerationService
- Entities: ReservationEntity
- Repositories: ReservationRepository

## Build & Run
```bash
mvn clean package -DskipTests
java -jar target/reservation-service-1.0.0-SNAPSHOT.jar
```
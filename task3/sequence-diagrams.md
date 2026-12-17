# Діаграми взаємодії (Sequence) для UC-01: Забронювати переговорну кімнату

## Сценарій 1: Успішне бронювання вільного слоту

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant BookingController
    participant MeetingRoomService
    participant BookingRepository
    participant PaymentService
    actor PaymentGateway

    User->>BookingController: createBooking(roomId, start, end)
    activate BookingController
    BookingController->>MeetingRoomService: checkAvailability(roomId, start, end)
    activate MeetingRoomService
    MeetingRoomService->>BookingRepository: hasOverlap(roomId, start, end)
    activate BookingRepository
    BookingRepository-->>MeetingRoomService: false
    deactivate BookingRepository
    MeetingRoomService-->>BookingController: available = true
    deactivate MeetingRoomService

    BookingController->>BookingRepository: saveBooking(PENDING)
    activate BookingRepository
    BookingRepository-->>BookingController: pendingBooking
    deactivate BookingRepository

    BookingController->>PaymentService: processPayment(pendingBooking.id, amount)
    activate PaymentService
    PaymentService->>PaymentGateway: charge()
    activate PaymentGateway
    PaymentGateway-->>PaymentService: paymentConfirmed
    deactivate PaymentGateway
    PaymentService-->>BookingController: paymentSuccess
    deactivate PaymentService

    alt payment confirmed
        BookingController->>BookingRepository: saveBooking(CONFIRMED)
        activate BookingRepository
        BookingRepository-->>BookingController: confirmedBooking
        deactivate BookingRepository
        BookingController-->>User: bookingConfirmed
    else payment declined
        BookingController->>BookingRepository: markPaymentFailed(pendingBooking.id)
        activate BookingRepository
        BookingRepository-->>BookingController: updated(PAYMENT_FAILED)
        deactivate BookingRepository
        BookingController-->>User: paymentDeclinedError
    end
    deactivate BookingController
```
## Сценарій 2: Відхилення пересічного слоту при збереженні суміжного інтервалу

```mermaid

sequenceDiagram
    autonumber
    actor User
    participant BookingController
    participant MeetingRoomService
    participant BookingRepository

    User->>BookingController: createBooking(roomId, 10:30, 11:30)
    activate BookingController
    BookingController->>MeetingRoomService: checkAvailability(roomId, 10:30, 11:30)
    activate MeetingRoomService
    MeetingRoomService->>BookingRepository: hasOverlap(roomId, 10:30, 11:30)
    activate BookingRepository
    BookingRepository-->>MeetingRoomService: true
    deactivate BookingRepository
    MeetingRoomService-->>BookingController: available = false
    deactivate MeetingRoomService

    alt overlapping interval [10:30, 11:30)
        BookingController-->>User: timeConflictError
    else adjacent interval [11:00, 12:00)
        BookingController->>MeetingRoomService: checkAvailability(roomId, 11:00, 12:00)
        activate MeetingRoomService
        MeetingRoomService->>BookingRepository: hasOverlap(roomId, 11:00, 12:00)
        activate BookingRepository
        BookingRepository-->>MeetingRoomService: false
        deactivate BookingRepository
        MeetingRoomService-->>BookingController: available = true
        deactivate MeetingRoomService
        BookingController-->>User: adjacentSlotAvailable
    end
    deactivate BookingController
```

## Сценарій 3: Переведення бронювання у PAYMENT_FAILED при помилці або таймауті оплати

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant BookingController
    participant BookingRepository
    participant PaymentService
    actor PaymentGateway

    User->>BookingController: createBooking(roomId, start, end)
    activate BookingController
    BookingController->>BookingRepository: saveBooking(PENDING)
    activate BookingRepository
    BookingRepository-->>BookingController: pendingBooking
    deactivate BookingRepository

    BookingController->>PaymentService: processPayment(pendingBooking.id, amount)
    activate PaymentService
    PaymentService->>PaymentGateway: charge()
    activate PaymentGateway
    PaymentGateway-->>PaymentService: timeoutOrDeclined
    deactivate PaymentGateway
    PaymentService-->>BookingController: paymentFailed
    deactivate PaymentService

    alt payment failed or timeout
        BookingController->>BookingRepository: markPaymentFailed(pendingBooking.id)
        activate BookingRepository
        BookingRepository-->>BookingController: updated(PAYMENT_FAILED)
        deactivate BookingRepository
        BookingController->>BookingRepository: releaseSlot(roomId, start, end)
        activate BookingRepository
        BookingRepository-->>BookingController: slotReleased
        deactivate BookingRepository
        BookingController-->>User: paymentFailedError
    else payment confirmed
        BookingController->>BookingRepository: saveBooking(CONFIRMED)
        activate BookingRepository
        BookingRepository-->>BookingController: confirmedBooking
        deactivate BookingRepository
        BookingController-->>User: bookingConfirmed
    end
    deactivate BookingController

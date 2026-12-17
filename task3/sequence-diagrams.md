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

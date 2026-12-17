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
    participant PaymentGateway

    User->>BookingController: createBooking(roomId, start, end)
    activate BookingController
    BookingController->>MeetingRoomService: checkAvailability(roomId, start, end)
    activate MeetingRoomService
    MeetingRoomService->>BookingRepository: hasOverlap(roomId, start, end)
    BookingRepository-->>MeetingRoomService: false
    MeetingRoomService-->>BookingController: available = true
    deactivate MeetingRoomService

    alt room and slot available
        BookingController->>PaymentService: processPayment(bookingDraftId, amount)
        activate PaymentService
        PaymentService->>PaymentGateway: charge()
        PaymentGateway-->>PaymentService: approved
        PaymentService-->>BookingController: paymentSuccess
        deactivate PaymentService
        BookingController->>BookingRepository: saveBooking(CONFIRMED)
        BookingRepository-->>BookingController: savedBooking
        BookingController-->>User: bookingConfirmed
    else slot unavailable
        BookingController-->>User: slotUnavailable
    end
    deactivate BookingController

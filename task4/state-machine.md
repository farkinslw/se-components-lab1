# Процес UC-01: Забронювати переговорну кімнату (Машина станів)

## 1. Обрана форма та обґрунтування
Обрано одну декларативну форму: **машина станів у Mermaid (`stateDiagram-v2`)**.
Причина вибору: процес UC-01 будується навколо зміни станів бронювання та стану часового слоту [start, end) залежно від наявності перетину інтервалів і результату оплати через зовнішній платіжний шлюз.

## 2. Машина станів (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> SelectingSlot : Резидент відкриває форму кімнати

    SelectingSlot --> CheckingAvailability : Резидент обирає кімнату та інтервал [start, end)

    state CheckDecision <<choice>>
    CheckingAvailability --> CheckDecision : checkAvailability / hasOverlap

    CheckDecision --> SlotConflict : [є перетин інтервалів, напр. 10:30-11:30 при 10:00-11:00]
    SlotConflict --> SelectingSlot : Повідомлення про конфлікт без створення бронювання (або повторний вибір)
    SlotConflict --> [*] : Резидент скасовує спробу

    CheckDecision --> AwaitingPayment : [слот вільний, вкл. суміжний 11:00-12:00] -> створюється бронювання та надсилається processPayment / charge() до PaymentGateway

    state PaymentOutcome <<choice>>
    AwaitingPayment --> PaymentOutcome : Отримано відповідь PaymentGateway або спрацював таймаут

    PaymentOutcome --> Confirmed : [оплата успішна / paymentSuccess]
    PaymentOutcome --> PaymentFailed : [відмова оплати або таймаут / timeoutOrDeclined]

    state ConfirmedFork <<fork>>
    Confirmed --> ConfirmedFork : Фіксується статус CONFIRMED та закріплюється слот

    ConfirmedFork --> NotifyResident : Повідомлення резиденту про успішне бронювання
    ConfirmedFork --> RecordBookingEvent : Фіксація події бронювання (Booking / Payment)

    state ConfirmedJoin <<join>>
    NotifyResident --> ConfirmedJoin
    RecordBookingEvent --> ConfirmedJoin

    ConfirmedJoin --> [*] : Бронювання завершено

    PaymentFailed --> SlotReleased : Звільнення слоту та повідомлення резиденту про збій/таймаут
    SlotReleased --> SelectingSlot : Повторна спроба на інший слот/час
    SlotReleased --> [*] : Завершення без бронювання

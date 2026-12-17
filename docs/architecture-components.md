# Компонентна архітектура BrewQueue (чернетка 1)

Діаграма описує основні компоненти системи замовлення кави та самовивозу, їхні інтерфейси, залежності та зовнішні інтеграції.

```mermaid
flowchart LR
    UI["Web/Mobile UI<br/>(provided: UserActions)"]
    API["Backend API<br/>(provided: REST/Auth<br/>required: OrderCmd, Query)"]
    OrderSvc["Order & Queue Service<br/>(provided: OrderCmd, QueueQuery)"]
    NotifSvc["Notification Service<br/>(provided: NotifyCmd)"]
    DAL["Data Access Layer<br/>(provided: RepoPort)"]
    DB[("PostgreSQL")]

    PaymentExt["External: Payment Provider"]
    MsgExt["External: Push/Email Provider"]

    UI -->|"uses REST/Auth"| API
    API -->|"calls OrderCmd/Query"| OrderSvc
    API -->|"calls NotifyCmd"| NotifSvc
    DAL -->|"used by OrderSvc (draft error)"| OrderSvc
    OrderSvc -->|"reads/writes DB"| DB
    API -->|"charges payment"| PaymentExt
    NotifSvc -->|"sends push/email"| MsgExt

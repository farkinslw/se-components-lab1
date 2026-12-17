# Компонентна архітектура BrewQueue

Діаграма показує межу системи, внутрішні компоненти з їхніми інтерфейсами, напрямок залежностей та зовнішні інтеграції.

```mermaid
flowchart LR
    subgraph BrewQueueSystem["Межа системи: BrewQueue"]
        UI["Web/Mobile UI<br/>(provided: UserActions)"]
        API["Backend API<br/>(provided: REST/Auth<br/>required: OrderCmd, Query)"]
        OrderSvc["Order & Queue Service<br/>(provided: OrderCmd, QueueQuery<br/>required: RepoPort, NotifyCmd)"]
        NotifSvc["Notification Service<br/>(provided: NotifyCmd<br/>required: MsgPort)"]
        DAL["Data Access Layer<br/>(provided: RepoPort, MsgPort<br/>required: DbConn)"]
        DB[("PostgreSQL")]
    end

    PaymentExt["Зовнішня система: Payment Provider"]
    MsgExt["Зовнішня система: Push/Email Provider"]

    UI -->|"uses REST/Auth"| API
    API -->|"uses OrderCmd, QueueQuery"| OrderSvc
    OrderSvc -->|"uses RepoPort"| DAL
    OrderSvc -->|"uses NotifyCmd"| NotifSvc
    NotifSvc -->|"uses MsgPort"| DAL
    DAL -->|"reads/writes via DbConn"| DB
    API -->|"initiates checkout"| PaymentExt
    DAL -->|"dispatches messages"| MsgExt

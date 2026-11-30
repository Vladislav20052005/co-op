## 1. Update

```mermaid
sequenceDiagram
    autonumber
    actor S as Subscriber
    actor P as Publisher

    participant BL as Business Logic
    participant DB as Database
    participant K as Kafka

    P->>BL: update
    BL->>DB: add new update
    DB-->>BL: ok

    BL->>K: push update
    K->>S: push update to users
```

## 2. Merge cron

```mermaid
sequenceDiagram
    autonumber
    actor C as Cron

    participant BL as Business Logic

    participant DB as Database
    participant OS as Object Storage

    C->>BL: alert
    BL->>OS: get the state
    OS-->>BL: state

    BL->>DB: get recent updates
    DB-->>BL: recent updates

    BL->>BL: merge

    BL->>OS: update the state
```

## 3. Request common state

```mermaid
sequenceDiagram
    autonumber
    actor C as Client

    participant BL as Business Logic

    participant DB as Database
    participant OS as Object Storage

    C->>BL: request
    BL->>OS: get the state
    OS-->>BL: state

    BL->>DB: get recent updates
    DB-->>BL: recent updates

    BL-->>C: common state (state + updates)

    C->>C: merge
```

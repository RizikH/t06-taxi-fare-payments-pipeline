# Silver ERD

Silver has 11 tables in three groups: city trips, client records, and payment events. Only primary keys are shown. `merchant` and `terminal` keep history (Type 2).

```mermaid
erDiagram
    COMMUNITY_AREA ||--o{ TAXI_TRIP : area
    COMMUNITY_AREA ||--o{ RIDESHARE_TRIP : area

    MERCHANT ||--o{ TERMINAL : has
    MERCHANT ||--o{ SETTLEMENT : paid
    TERMINAL ||--o{ CARD_TRANSACTION : records
    DRIVER ||--o{ CARD_TRANSACTION : drives
    SETTLEMENT ||--o{ CARD_TRANSACTION : includes
    CARD_TRANSACTION ||--o{ CHARGEBACK : disputed

    PAYMENT ||--o{ PAYMENT_EVENT : steps

    COMMUNITY_AREA { int area_number PK }
    TAXI_TRIP { string trip_id PK }
    RIDESHARE_TRIP { string trip_id PK }
    MERCHANT { string merchant_sk PK }
    TERMINAL { string terminal_sk PK }
    DRIVER { string driver_id PK }
    SETTLEMENT { string settlement_id PK }
    CARD_TRANSACTION { string transaction_id PK }
    CHARGEBACK { string chargeback_id PK }
    PAYMENT { string payment_id PK }
    PAYMENT_EVENT { string event_id PK }
```

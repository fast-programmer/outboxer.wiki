```mermaid
classDiagram
    class Contact {
    }

    class Invoice {
    }

    class Event {
        +integer id
        +datetime created_at
        +integer eventable_id
        +text eventable_type
        +text type
        +jsonb payload
    }

    class OutboxerEvent {
        +integer id
        +text status
        +datetime created_at
        +datetime updated_at
        +integer outboxer_eventable_id
        +text outboxer_eventable_type
    }

    class OutboxerException {
        +integer id
        +text class_name
        +text message_text
        +text[] backtrace
        +integer outboxer_event_id
    }

    Invoice "1" *-- "*" Event : has many
    Contact "1" *-- "*" Event : has many

    Event "1" *-- "0..1" OutboxerEvent : creates
    OutboxerEvent "1" *-- "0..*" OutboxerException : logs
```
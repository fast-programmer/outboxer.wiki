```mermaid
erDiagram
    outboxer_messages {
        string status
        string messageable_id
        string messageable_type
        datetime created_at
        datetime updated_at
        string updated_by_publisher_name
        bigint updated_by_publisher_id
    }
    outboxer_publishers {
        string name
        string status
        json settings
        json metrics
        datetime created_at
        datetime updated_at
    }
    outboxer_exceptions {
        bigint message_id
        string class_name
        text message_text
        datetime created_at
    }
    outboxer_frames {
        bigint exception_id
        int index
        text text
    }
    outboxer_settings {
        string name
        string value
        datetime created_at
        datetime updated_at
    }
    outboxer_signals {
        string name
        bigint publisher_id
        datetime created_at
    }

    outboxer_messages ||--o{ outboxer_exceptions : "has"
    outboxer_exceptions ||--o{ outboxer_frames : "has"
    outboxer_publishers ||--o{ outboxer_signals : "sends"
    outboxer_publishers ||--o{ outboxer_messages : "updates"

```
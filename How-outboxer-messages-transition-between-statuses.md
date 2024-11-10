```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> dequeued
    dequeued --> publishing
    dequeued --> failed
    publishing --> published
    publishing --> failed
    published --> deleted
    failed --> queued
    deleted --> [*]
```
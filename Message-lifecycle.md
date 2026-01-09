```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> publishing
    publishing --> published
    published --> [*]
    publishing --> failed
    failed --> queued
```
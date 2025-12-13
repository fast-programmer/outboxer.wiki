```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> publishing
    publishing --> published
    publishing --> failed
    published --> [*]
    failed --> queued
    failed --> [*]
```
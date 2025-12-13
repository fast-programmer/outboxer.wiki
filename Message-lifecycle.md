```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> publishing
    publishing --> queued
    publishing --> published
    publishing --> failed
    published --> [*]
    failed --> queued
    failed --> [*]
```
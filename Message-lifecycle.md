```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> buffered
    buffered --> queued
    buffered --> publishing
    publishing --> published
    publishing --> queued
    publishing --> failed
    published --> [*]
    failed --> queued
    failed --> [*]
```
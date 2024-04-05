```mermaid
stateDiagram-v2
    [*] --> backlogged
    backlogged --> queued
    queued --> backlogged
    queued --> publishing
    publishing --> deleted
    publishing --> failed
    failed --> backlogged
    failed --> deleted
    deleted --> [*]
```
```mermaid
stateDiagram-v2
    [*] --> unpublished
    unpublished --> publishing: unpublished!
    publishing --> (deleted): published!
    publishing --> failed: failed!
    failed --> unpublished: republish!
    (deleted) --> [*]
```
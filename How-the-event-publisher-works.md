```mermaid
sequenceDiagram
    participant EventHandlerWorker as EventHandlerWorker
    participant BinEventPublisher as bin/event_publisher
    participant OutboxerEvent as Outboxer::Event

    loop
        activate BinEventPublisher
        BinEventPublisher->>OutboxerEvent: publish!
        activate OutboxerEvent
        OutboxerEvent->>BinEventPublisher: yield outboxer eventable
        BinEventPublisher->>EventHandlerWorker: perform_async outboxer eventable id
        activate EventHandlerWorker
        EventHandlerWorker->>BinEventPublisher: job id
        deactivate EventHandlerWorker
        BinEventPublisher->>OutboxerEvent: yield back
        deactivate OutboxerEvent

        alt Interrupt
            BinEventPublisher->>BinEventPublisher: break loop
        else Outboxer Event NotFound
            BinEventPublisher->>BinEventPublisher: sleep 1
        else Standard Error
            BinEventPublisher->>BinEventPublisher: sleep 1
        end
        deactivate BinEventPublisher
    end
```
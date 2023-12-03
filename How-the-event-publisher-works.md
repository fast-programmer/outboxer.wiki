# Sequence Diagram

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

# bin/publisher

```ruby
#!/usr/bin/env ruby

require_relative '../config/environment'

logger = Logger.new($stdout)
logger.level = Logger::INFO

loop do
  Outboxer::Event.publish! do |outboxer_eventable|
    EventHandlerWorker.perform_async({ 'event' => { 'id' => outboxer_eventable.id } })
  end
rescue Interrupt
  logger.warn "\nCTRL+C detected. Exiting gracefully..."

  break
rescue => Outboxer::Event::NotFound
  sleep 1
rescue => exception
  logger.error("Exception raised: #{exception.class}: #{exception.message}\n" \
    "#{exception.backtrace.join("\n")}")

  sleep 1
end
```
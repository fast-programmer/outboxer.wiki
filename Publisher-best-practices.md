# Best practices

Publisher block should publish to a message broker and optionally log information for troubleshooting.

It should not run application logic, CPU expensive operations.

It should also be very lightweight and not load your full rails environment.

## Sidekiq

Create a new job to handle publishing

`touch app/jobs/outboxer_integration/message/publisher.rb`

```ruby
module OutboxerIntegration
  module Message
    class PublishJob
      include Sidekiq::Job

      def perform(args)
        # TODO: handle messageable here
      end
    end
  end
end
```

```
Outboxer::Publisher.publish do |message|
  OutboxerIntegration::Message::PublishJob.perform_async({
    'messageable_id' => message[:messageable_id],
    'messageable_type' => message[:messageable_type] })
end
```
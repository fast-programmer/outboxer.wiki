# Best practices

## Sidekiq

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
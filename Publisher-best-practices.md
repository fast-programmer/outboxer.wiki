# Best practices

Purpose: The publisher block should primarily interact with a message broker to publish messages and may optionally log details for troubleshooting.

Performance: It should avoid running application logic or CPU-intensive operations to maintain efficiency.

Environment: Ensure the publisher is lightweight and does not unnecessarily load the entire Rails environment.

## Sidekiq

```
bin/rails generate job OutboxerIntegration::Message::Publisher
```

```ruby
# app/jobs/outboxer_integration/message/publish_job.rb

module OutboxerIntegration
  module Message
    class PublishJob
      include Sidekiq::Job

      def perform(args)
        # TODO: handle messageable here

        logger.info "Outboxer published message #{message[:id]} for "\
          "#{message[:messageable_type]}::#{message[:messageable_id]}"
      end
    end
  end
end
```

```ruby
# bin/outboxer_publisher

Outboxer::Publisher.publish do |message|
  OutboxerIntegration::Message::PublishJob.perform_async({
    'messageable_id' => message[:messageable_id],
    'messageable_type' => message[:messageable_type] })
end
```
# Best practices

Purpose: The publisher block should primarily interact with a message broker to publish messages and may optionally log details for troubleshooting.

Performance: It should avoid running application logic or CPU-intensive operations to maintain efficiency.

Environment: Ensure the publisher is lightweight and does not unnecessarily load the entire Rails environment.

## Sidekiq

```
bin/rails generate job OutboxerIntegration::Message::Router
```

```ruby
# app/jobs/outboxer_integration/message/route_job.rb

module OutboxerIntegration
  module Message
    class RouteJob
      include Sidekiq::Job

      def perform(args)
        case args['messageable_type']
        when 'TestEvent'
          # TODO: call handle
        end

        logger.info "Outboxer routed message #{message[:id]} for "\
          "#{message[:messageable_type]}::#{message[:messageable_id]}"
      end
    end
  end
end
```

```ruby
# bin/outboxer_publisher

Outboxer::Publisher.publish do |message|
  OutboxerIntegration::Message::RouteJob.perform_async({
    'messageable_id' => message[:messageable_id],
    'messageable_type' => message[:messageable_type] })
end
```
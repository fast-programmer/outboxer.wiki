# Best practices

## Sidekiq

Update the publisher to require a job that is shared between the publisher script and your existing sidekiq backend.


```ruby
# bin/outboxer_publisher

Outboxer::Publisher.publish do |message|
  OutboxerIntegration::Message::PublishJob.perform_async({
    'messageable_id' => message[:messageable_id],
    'messageable_type' => message[:messageable_type] })
end
```

```
bin/rails generate job OutboxerIntegration::Message::Publish
```

```ruby
# app/jobs/outboxer_integration/message/publish_job.rb

module OutboxerIntegration
  module Message
    class PublishJob
      include Sidekiq::Job

      def perform(args)
        case args['messageable_type']
        when 'OutboxerIntegration::Models::Test::Event'
          OutboxerIntegration::Test::EventJob.perform_async({ 'id' => message[:messageable_id] })
        end

        logger.info "Outboxer published message #{message[:id]} for "\
          "#{message[:messageable_type]}::#{message[:messageable_id]}"
      end
    end
  end
end
```
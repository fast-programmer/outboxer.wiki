# Redis

## Sidekiq

```ruby
#!/usr/bin/env ruby

require 'bundler/setup'
require 'outboxer'
require 'sidekiq'

require_relative '../app/jobs/event_created_job'

Sidekiq.configure_client do |config|
  redis_url = ENV['REDIS_URL'] || 'redis://localhost:6379/0'
  config.redis = { url: redis_url, size: 5 }
end

environment = ENV['RAILS_ENV'] || 'development'
config = Outboxer::Database.config(environment: environment)
Outboxer::Database.connect!(config: config.merge('pool' => 6))

Outboxer::Publisher.publish!(
  thread_count: 5, queue_size: 10, poll_interval: 1,
  logger: Outboxer::Logger.new($stdout, level: Outboxer::Logger::DEBUG)
) do |outboxer_message|
  case outboxer_message.outboxer_messageable_type
  when 'Event'
    EventCreatedJob.perform_async({ 'id' => outboxer_message.outboxer_messageable_id })
  end
end
```

```
bin/sidekiq_publisher
REDIS_URL=redis://localhost:6379/0 RAILS_ENV=development bin/sidekiq_publisher
```

## Bunny

```ruby
#!/usr/bin/env ruby

require 'bundler/setup'
require 'outboxer'
require 'bunny'

rabbitmq_url = ENV['RABBITMQ_URL'] || 'amqp://localhost:5672'
connection = Bunny.new(rabbitmq_url)
connection.start

channel = connection.create_channel
queue = channel.queue('events', durable: true)

environment = ENV['RAILS_ENV'] || 'development'
config = Outboxer::Database.config(environment: environment)
Outboxer::Database.connect!(config: config.merge('pool' => 6))

Outboxer::Publisher.publish!(
  thread_count: 5, queue_size: 10, poll_interval: 1,
  logger: Outboxer::Logger.new($stdout, level: Outboxer::Logger::DEBUG)
) do |outboxer_message|
  case outboxer_message.outboxer_messageable_type
  when 'Event'
    event_data = { 'id' => outboxer_message.outboxer_messageable_id }
    queue.publish(event_data.to_json, persistent: true)
  end
end

at_exit { connection.close }
```

```
RABBITMQ_URL=amqp://localhost:5672 RAILS_ENV=staging bin/bunny_publisher
```
You can integrate Outboxer with:

* Sidekiq
* SQS
* RabbitMQ (bunny)
* Kafka (ruby-kafka)

---


# Sidekiq

```ruby
require "sidekiq"
require "connection_pool"

Sidekiq.configure_client do |config|
  config.redis = { url: ENV.fetch("REDIS_URL", "redis://localhost:6379/0"), size: 5 }
end

Outboxer::Publisher.publish_messages(batch_size: 1_000, concurrency: 5) do |publisher, messages|
  begin
    job_ids = Sidekiq::Client.push_bulk(
      messages.map do |message|
        {
          "class" => message[:messageable_type].to_s.sub(/Event$/, "Job"),
          "args"  => [message[:messageable_id]],
        }
      end
    )
  rescue => error
    Outboxer::Publisher.update_messages(
      publisher_id: publisher[:id],
      publisher_name: publisher[:name],
      failed_messages: messages.map do |message|
        {
          id: message[:id],
          exception: {
            class_name: error.class.name,
            message_text: error.message,
            backtrace: error.backtrace.join("\n")
          }
        }
      end
    )
  else
    published_messages, failed_messages = messages.zip(job_ids).partition { |_, job_id| job_id }

    Outboxer::Publisher.update_messages(
      publisher_id: publisher[:id],
      publisher_name: publisher[:name],
      published_message_ids: published_messages.map { |message, _| message[:id] },
      failed_messages: failed_messages.map do |message, _|
        {
          id: message[:id],
          exception: {
            message_text: "Job not enqueued (blocked by client middleware)"
          }
        }
      end
    )
  end
end
```

---

# SQS

```ruby
#!/usr/bin/env ruby

require "bundler/setup"
require "outboxer"
require "aws-sdk-sqs"

cli_options = Outboxer::Publisher.parse_cli_options(ARGV)
environment = cli_options.delete(:environment) || ENV["APP_ENV"] || ENV["RAILS_ENV"] || "development"
options = Outboxer::Publisher::PUBLISH_MESSAGES_DEFAULTS.merge(cli_options)

database_config = Outboxer::Database.config(
  environment: environment,
  pool: Outboxer::Publisher.pool(concurrency: options[:concurrency])
)

Outboxer::Database.connect(config: database_config)

sqs_client = Aws::SQS::Client.new(region: ENV.fetch("AWS_REGION", "us-east-1"))
sqs_queue_url = ENV.fetch("SQS_QUEUE_URL")

begin
  Outboxer::Publisher.publish_messages(batch_size: options[:batch_size]) do |publisher, messages|
    begin
      response = sqs_client.send_message_batch(
        queue_url: sqs_queue_url,
        entries: messages.map do |message|
          {
            id: message[:id].to_s,
            message_body: {
              messageable_type: message[:messageable_type],
              messageable_id: message[:messageable_id]
            }.to_json
          }
        end
      )
    rescue => error
      Outboxer::Publisher.update_messages(
        publisher_id: publisher[:id],
        publisher_name: publisher[:name],
        failed_messages: messages.map do |message|
          {
            id: message[:id],
            exception: {
              class_name: error.class.name,
              message_text: error.message,
              backtrace: error.backtrace
            }
          }
        end
      )
    else
      Outboxer::Publisher.update_messages(
        publisher_id: publisher[:id],
        publisher_name: publisher[:name],
        published_message_ids: response.successful.map { |entry| { id: entry.id.to_i } },
        failed_messages: response.failed.map do |entry|
          {
            id: entry.id.to_i,
            exception: {
              class_name: "Aws::SQS::Types::BatchResultErrorEntry",
              message_text: "code=#{entry.code}, message=#{entry.message}, sender_fault=#{entry.sender_fault}"
            }
          }
        end
      )
    end
  end
ensure
  Outboxer::Database.disconnect
end

```

---

# RabbitMQ

```ruby
# bin/outboxer_publisher

require "bunny"

connection = Bunny.new(ENV["RABBITMQ_URL"] || "amqp://localhost")
connection.start

channels = Array.new((ENV["CONCURRENCY"] || 1).to_i) do
  ch = connection.create_channel
  ch.confirm_select
  ch
end
channel_count = channels.size

thread_local_channel = -> {
  channels[Thread.current.object_id % channel_count]
}

Outboxer::Publisher.publish_message(...) do |message|
  channel = thread_local_channel.call

  channel.default_exchange.publish(
    message.to_json,
    routing_key: "outboxer.events.#{message[:messageable_type].underscore}"
  )

  channel.wait_for_confirms
end

at_exit do
  channels.each { |ch| ch.close if ch.open? }
  connection.close if connection.open?
end
```

---

# Kafka

```ruby
# bin/outboxer_publisher

require "kafka"

kafka = Kafka.new([ENV["KAFKA_BROKERS"] || "localhost:9092"])
producer = kafka.async_producer

Outboxer::Publisher.publish_message(...) do |message|
  producer.produce(
    message.to_json,
    topic: "outboxer.events",
    key: message[:messageable_type]
  )
end

at_exit { producer.shutdown }
```

---
You can integrate Outboxer with:

* Sidekiq
* RabbitMQ (bunny)
* Kafka (ruby-kafka)

---


# Sidekiq

```ruby
# bin/outboxer_publisher

require "sidekiq"
require_relative "../app/jobs/event_created_job"

Sidekiq.configure_client do |client_config|
  client_config.redis = {
    url: ENV["REDIS_URL"] || "redis://localhost:6379",
    size: (ENV["CONCURRENCY"] || 1).to_i
  }
end

Outboxer::Publisher.publish_message(...) do |message|
  EventCreatedJob.perform_async(message[:messageable_id])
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
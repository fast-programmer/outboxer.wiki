# Integrations

You can integrate Outboxer with:

* Sidekiq
* RabbitMQ (bunny)
* Kafka (ruby-kafka)

---

## Sidekiq

```ruby
require "sidekiq"
require_relative "../app/jobs/event_created_job"

Sidekiq.configure_client do |client_config|
  client_config.redis = {
    url: ENV["REDIS_URL"] || "redis://localhost:6379",
    size: options[:concurrency]
  }
  client_config.logger = logger
end

Outboxer::Publisher.publish_message(...) do |message|
  EventCreatedJob.perform_async(message[:messageable_id], message[:messageable_type])
end
```

---

## RabbitMQ

```ruby
require "bunny"

connection = Bunny.new(ENV["RABBITMQ_URL"] || "amqp://localhost")
connection.start
channel = connection.create_channel
exchange = channel.direct("outboxer")

Outboxer::Publisher.publish_message(...) do |message|
  exchange.publish(
    message.to_json,
    routing_key: "outboxer.events.#{message[:messageable_type].underscore}"
  )
end

at_exit { connection.close }
```

---

## 🛜 Kafka

```ruby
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
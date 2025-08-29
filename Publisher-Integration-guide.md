This guide shows how to integrate th `Outboxer::Publisher.publish_message` block with the most common job queues and message brokers.

Examples below demonstrate how to:

- Publish messages from `Outboxer::Publisher`
- Ensure optimised connection pool setup
- Enable concurrency
- Initialize threadsafe clients with `Thread.current`
- Guard so only messages where `messageable_type` ends with `Event` are published
- Map `messageable_id` → `id` and `messageable_type` → `type`

---

## Summary

The multithreaded publisher yields two hashes concurrently:

```ruby
Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  # publisher: { id:, name: }
  # message: { id:, messageable_id:, messageable_type: }
end
```

---

## Integrations

### Action Cable

#### Backend channel

```ruby
class EventCreatedChannel < ApplicationCable::Channel
  def subscribed
    stream_from "event_created"
  end
end
```

#### Publisher block

```ruby
Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    ActionCable.server.broadcast(
      "event_created",
      { id: message[:messageable_id], type: message[:messageable_type] }
    )
  end
end
```

#### Frontend subscription

```javascript
consumer.subscriptions.create("EventCreatedChannel", {
  received(data) {
    console.log("event:", data);
  },
});
```


####

### Sidekiq

#### Enable superfetch

If you're using Sidekiq Pro, it is strongly recommended to enable [superfetch](https://github.com/sidekiq/sidekiq/wiki/Reliability/85d49e4a3dabbd7196dd99b3ae918fb1086cde8c#using-super_fetch) to prevent Sidekiq from loosing jobs during a crash.

```ruby
Sidekiq.configure_server do |config|
  config.super_fetch!
end
```

#### When event created, perform event created job async

```ruby
Accountify::InvoiceCreatedEvent { id: "12345" }
-> EventCreatedJob.perform_async("12345", "Accountify::InvoiceCreatedEvent")
```

```ruby
require "sidekiq"
require_relative "app/jobs/event_created_job"

CONCURRENCY = 5
Sidekiq.configure_client { |client| client.redis = { size: CONCURRENCY + 2 } }

Outboxer::Publisher.publish_message(concurrency: CONCURRENCY) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    jid = EventCreatedJob.perform_async(message[:messageable_id], message[:messageable_type])

    if jid.nil?
      raise(
        "EventCreatedJob.perform_async returned nil for " \
        "message id=#{message[:id]} "\
        "messageable_type=#{message[:messageable_type]} " \
        "messageable_id=#{message[:messageable_id]} " \
      )
  end
end
```

#### When event created, perform same job async

```ruby
Accountify::InvoiceCreatedEvent -> { id: "12345" }
Accountify::InvoiceCreatedJob.perform_async("12345")
```

```ruby
require "sidekiq"

CONCURRENCY = 5
Sidekiq.configure_client { |client| client.redis = { size: CONCURRENCY + 2 } }

Outboxer::Publisher.publish_message(concurrency: CONCURRENCY) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    job_class = message[:messageable_type].sub(/Event\z/, "Job")
    jid = Sidekiq::Client.push("class" => job_class, "args" => [message[:messageable_id]])

    if jid.nil?
      raise(
        "Sidekiq::Client#push returned nil for "\
        "message id=#{message[:id]} "\
        "messageable_type=#{message[:messageable_type]} " \
        "messageable_id=#{message[:messageable_id]}"
      ) 
  end
end
```

### When event created, perform custom job async (using a mapping)

```ruby
InvoiceCreatedEvent { id: "12345" } ->
Accountify::InvoiceCreatedJob.perform_async("12345", "Accountify::InvoiceCreatedEvent")
```

```ruby
require "sidekiq"

CONCURRENCY = 5
Sidekiq.configure_client { |client| client.redis = { size: CONCURRENCY + 2 } }

EVENT_TO_JOB = {
  "InvoiceCreatedEvent" => "Accountify::InvoiceCreatedJob",
  "UserCreatedEvent"    => "IAM::UserCreatedJob",
}

Outboxer::Publisher.publish_message(concurrency: CONCURRENCY) do |publisher, message|
  job_class = EVENT_TO_JOB[message[:messageable_type]]

  if job_class
    jid = Sidekiq::Client.push("class" => job_class, "args" => [message[:messageable_id]])

    if jid.nil?
      raise(
        "Sidekiq::Client#push returned nil for " \
        "message id=#{message[:id]} " \
        "messageable_type=#{message[:messageable_type]} " \
        "messageable_id=#{message[:messageable_id]}"
      )
    end
  end
end
```

**Note:** to handle new events, this option requires the publisher to be redeployed.

---

### AWS SQS
```ruby
require "aws-sdk-sqs"

Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    aws_sqs_resource = Thread.current[:aws_sqs_resource] ||= Aws::SQS::Resource.new(region: "us-east-1")
    aws_sqs_queue = Thread.current[:aws_sqs_queue] ||= aws_sqs_resource.create_queue(queue_name: "event-created")
    aws_sqs_queue.send_message(
      message_body: {
        id: message[:messageable_id],
        type: message[:messageable_type]
      }.to_json
    )
  end
end
```

---

### RabbitMQ / Bunny
```ruby
require "bunny"

Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    bunny_connection = Thread.current[:bunny_connection] ||= Bunny.new.tap(&:start)
    bunny_channel = Thread.current[:bunny_channel] ||= bunny_connection.create_channel
    bunny_channel.confirm_select unless bunny_channel.using_publisher_confirmations?
    bunny_channel.default_exchange.publish(
      {
        id: message[:messageable_id],
        type: message[:messageable_type]
      }.to_json,
      routing_key: "event.created",
      persistent: true
    )
    bunny_channel.wait_for_confirms
  end
end
```

---

### Kafka (ruby-kafka)
```ruby
require "kafka"

Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    kafka_client = Thread.current[:kafka_client] ||= Kafka.new
    kafka_producer = Thread.current[:kafka_producer] ||= kafka_client.producer(required_acks: :all)
    kafka_producer.produce(
      {
        id: message[:messageable_id],
        type: message[:messageable_type]
      }.to_json,
      topic: "event_created",
      key: message[:messageable_id]
    )
    kafka_producer.deliver_messages
  end
end
```

---

### Redis Streams
```ruby
require "redis"
require "connection_pool"

REDIS_POOL = ConnectionPool.new(size: 5) { Redis.new }

Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    REDIS_POOL.with do |redis_conn|
      redis_conn.xadd("event_created",
        {
          "id" => message[:messageable_id],
          "type" => message[:messageable_type]
        }
      )
    end
  end
end
```

---

### Google Cloud Pub/Sub
```ruby
require "google/cloud/pubsub"

Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    gcp_pubsub_client = Thread.current[:gcp_pubsub_client] ||= Google::Cloud::Pubsub.new
    gcp_pubsub_topic = Thread.current[:gcp_pubsub_topic] ||= gcp_pubsub_client.topic("event-created")
    gcp_pubsub_topic.publish(
      {
        id: message[:messageable_id],
        type: message[:messageable_type]
      }.to_json
    )
  end
end
```

---

### ActiveMQ / STOMP
```ruby
require "stomp"

Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    stomp_client = Thread.current[:stomp_client] ||= Stomp::Client.new
    stomp_client.publish(
      "/queue/event.created",
      {
        id: message[:messageable_id],
        type: message[:messageable_type]
      }.to_json,
      { "persistent" => "true" }
    )
  end
end
```

---

### NATS JetStream
```ruby
require "nats/io/client"

Outboxer::Publisher.publish_message(concurrency: 5) do |publisher, message|
  if message[:messageable_type].end_with?("Event")
    nats_connection = Thread.current[:nats_connection] ||= NATS::IO::Client.new.tap { |c| c.connect }
    nats_jetstream = Thread.current[:nats_jetstream] ||= nats_connection.jetstream
    nats_jetstream.publish(
      "event.created",
      {
        id: message[:messageable_id],
        type: message[:messageable_type]
      }.to_json
    )
  end
end
```

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## License

MIT

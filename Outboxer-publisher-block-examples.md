This page shows how to implement different message publishing strategies inside your `bin/outboxer_publisher` script using Sidekiq, RabbitMQ (Bunny), and Kafka (ruby-kafka).

The block passed to `Outboxer::Publisher.publish_messages` is responsible for publishing each message and marking it as either `published` or `failed`.

## Message Format

Messages passed into the block are hashes with at least:

```ruby
{
  id: Integer,
  messageable_type: String,
  messageable_id: Integer,
  ...
}
```

## Sidekiq Integration

### Single Job Per Message

```ruby
messages.each do |message|
  job_class = Object.const_get("#{message[:messageable_type]}CreatedJob")
  job_class.perform_async(message[:id])

  Outboxer::Message.published_by_ids(
    ids: [message[:id]],
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
rescue => exception
  Outboxer::Message.failed_by_ids(
    ids: [message[:id]],
    exception: exception,
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
end
```

### Bulk Push

```ruby
begin
  jobs = messages.map do |message|
    job_class = Object.const_get("#{message[:messageable_type]}CreatedJob")
    [job_class, [message[:id]]]
  end

  jobs.group_by(&:first).each do |job_class, grouped_jobs|
    Sidekiq::Client.push_bulk(
      'class' => job_class,
      'args'  => grouped_jobs.map(&:last)
    )
  end

  Outboxer::Message.published_by_ids(
    ids: messages.map { |m| m[:id] },
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
rescue => exception
  Outboxer::Message.failed_by_ids(
    ids: messages.map { |m| m[:id] },
    exception: exception,
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
end
```

## RabbitMQ (Bunny) Integration

### Per-Message Publish

```ruby
messages.each do |message|
  RabbitmqClient.channel.default_exchange.publish(
    message.to_json,
    routing_key: message[:messageable_type].underscore,
    persistent: true
  )

  Outboxer::Message.published_by_ids(
    ids: [message[:id]],
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
rescue => exception
  Outboxer::Message.failed_by_ids(
    ids: [message[:id]],
    exception: exception,
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
end
```

## Kafka Integration (ruby-kafka)

### Single Message

```ruby
messages.each do |message|
  KafkaClient.producer.produce(
    message.to_json,
    topic: "events",
    key: message[:messageable_type]
  )

  Outboxer::Message.published_by_ids(
    ids: [message[:id]],
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
rescue => exception
  Outboxer::Message.failed_by_ids(
    ids: [message[:id]],
    exception: exception,
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
end

KafkaClient.producer.deliver_messages
```

### Bulk Produce + Deliver

```ruby
begin
  messages.each do |message|
    KafkaClient.producer.produce(
      message.to_json,
      topic: "events",
      key: message[:messageable_type]
    )
  end

  KafkaClient.producer.deliver_messages

  Outboxer::Message.published_by_ids(
    ids: messages.map { |m| m[:id] },
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
rescue => exception
  Outboxer::Message.failed_by_ids(
    ids: messages.map { |m| m[:id] },
    exception: exception,
    publisher_id: publisher[:id],
    publisher_name: publisher[:name]
  )
end
```

## Notes

- Always call `published_by_ids` or `failed_by_ids` for every message.
- For bulk publishing, you must still mark all messages to avoid them being stuck in "publishing" state.
- These examples assume each message can be mapped to a job or topic using `messageable_type`.

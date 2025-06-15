This page shows how to implement different message publishing strategies inside your `bin/outboxer_publisher` script using Sidekiq, RabbitMQ (Bunny), and Kafka (ruby-kafka).

The block passed to `Outboxer::Publisher.publish_messages` is responsible for publishing each message and marking it as either `published` or `failed`.

## Sidekiq Integration

### Single message

```ruby
require 'sidekiq'

Outboxer::Publisher.publish_messages do |publisher, messages|
  messages.each do |message|
    Sidekiq::Client.push(
      'class' => "#{message[:messageable_type]}CreatedJob",
      'args'  => [message[:id]]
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
end
```

### Bulk messages

```ruby
require 'sidekiq'

Outboxer::Publisher.publish_messages do |publisher, messages|
  begin
    grouped_jobs = messages.group_by do |message|
      "#{message[:messageable_type]}CreatedJob"
    end

    grouped_jobs.each do |job_class_name, grouped_messages|
      Sidekiq::Client.push_bulk(
        'class' => job_class_name,
        'args'  => grouped_messages.map { |message| [message[:id]] }
      )
    end

    Outboxer::Message.published_by_ids(
      ids: messages.map { |message| message[:id] },
      publisher_id: publisher[:id],
      publisher_name: publisher[:name]
    )
  rescue => exception
    Outboxer::Message.failed_by_ids(
      ids: messages.map { |message| message[:id] },
      exception: exception,
      publisher_id: publisher[:id],
      publisher_name: publisher[:name]
    )
  end
end
```

## RabbitMQ (Bunny) Integration

```ruby
require "bunny"

RabbitmqClient = Bunny.new.start
channel = RabbitmqClient.create_channel
exchange = channel.default_exchange

Outboxer::Publisher.publish_messages do |publisher, messages|
  messages.each do |message|
    begin
      exchange.publish(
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
  end
end
```

## Kafka Integration (ruby-kafka)

```ruby
require "kafka"

KafkaClient = Kafka.new(["localhost:9092"])
producer = KafkaClient.producer

topic = "messages"

Outboxer::Publisher.publish_messages do |publisher, messages|
  begin
    messages.each do |message|
      producer.produce(
        message.to_json,
        topic: topic,
        key: "#{message[:messageable_type]}:#{message[:messageable_id]}"
      )
    end

    producer.deliver_messages

    Outboxer::Message.published_by_ids(
      ids: messages.map { |message| message[:id] },
      publisher_id: publisher[:id],
      publisher_name: publisher[:name]
    )
  rescue => exception
    Outboxer::Message.failed_by_ids(
      ids: messages.map { |message| message[:id] },
      exception: exception,
      publisher_id: publisher[:id],
      publisher_name: publisher[:name]
    )
  end
end
```

## Notes

- Always call `published_by_ids` or `failed_by_ids` for every message.
- For bulk publishing, you must still mark all messages to avoid them being stuck in "publishing" state.
- These examples assume each message can be mapped to a job or topic using `messageable_type`.

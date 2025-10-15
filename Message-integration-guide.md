# 📨 Outboxer

A transactional outbox pattern for Ruby and ActiveRecord  
Reliable message delivery for event-driven systems — simple, atomic, and consistent.

## 🚀 Overview

Outboxer provides a battle-tested outbox pattern implementation in Ruby.  
It ensures that domain events are written atomically with your business transaction and later published at least once — preserving durability and delivery reliability across system boundaries.

The library is designed for:

- Event-driven architectures (e.g., Sidekiq, Kafka, RabbitMQ, SQS)
- Reliable background processing
- Cross-database portability (PostgreSQL / MySQL)
- High-throughput message publishing with full observability

## ✨ Key Features

- Atomic enqueueing — messages are queued in the same transaction as your domain write.
- Optimistic locking — all updates enforce lock_version for consistency.
- Stateless publisher — safely resumes after restart.
- At-least-once delivery — ensures events are not lost even in failure scenarios.
- Cross-database SQL — portable between PostgreSQL and MySQL.
- Thread-safe design — suitable for multi-threaded publishers or schedulers.
- Built-in metrics — track throughput, latency, and failure rate.

## 🧩 Installation

Add this line to your Gemfile:

```ruby
gem 'outboxer'
```

Then execute:

```bash
bundle install
```

Generate and run the migrations:

```bash
rails generate outboxer:install
rails db:migrate
```

## ⚙️ Configuration

Outboxer works with any ActiveRecord-backed Ruby process.

```ruby
# config/initializers/outboxer.rb
Outboxer.configure do |config|
  config.partition_count = 64
  config.logger = Rails.logger
end
```

## 💡 Usage

### 1. Queue a Message

Queue messages atomically inside a transaction:

```ruby
Outboxer::Message.queue(
  messageable_type: "Event",
  messageable_id: "AA5312"
)
# => { id: 1, lock_version: 1, status: "queued" }
```

This creates a message with status queued.

In before_create
```ruby
class Event < ApplicationRecord
  before_create do |event|
    Outboxer::Message.queue(
      messageable_type: event.class.name,
      messageable_id: event.id
    )
  end
end
```

This ensures every new Event record has a corresponding outbox message ready to be published once the transaction commits successfully.

### 2. Publish Messages

**With a Block**
```ruby
Outboxer::Message.publish do |message|
  EventCreatedJob.perform_async(message)
end
# => { id: 1, status: "published" }
```

**Without a Block**
```ruby
message = Outboxer::Message.publish
# => { id: 1, lock_version: 2, status: "publishing" }
```

When called with a block, the message is yielded for publishing and then marked as published once the block completes.  
When called without a block, it transitions the message with status queued → publishing and returns control to the caller.

### 3. Mark as Published
```ruby
Outboxer::Message.published(
  id: message[:id],
  lock_version: message[:lock_version]
)
# => { id: 1, status: "published" }
```
This deletes the message after it has been successfully published.

### 4. Mark as Failed
```ruby
Outboxer::Message.publishing_failed(
  id: message[:id],
  lock_version: message[:lock_version]
)
# => { id: 1, lock_version: 3, status: "failed" }
```
This transitions a message with status publishing → failed.

### 5. Requeue or Delete

Requeue a failed message for retry:
```ruby
Outboxer::Message.requeue(
  id: message[:id],
  lock_version: message[:lock_version]
)
# => { id: 1, lock_version: 4, status: "queued" }
```
This transitions a message with status failed → queued.

Delete a message manually:
```ruby
Outboxer::Message.delete(
  id: message[:id],
  lock_version: message[:lock_version]
)
# => { id: 1, status: "deleted" }
```
This deletes the message, typically used after it has been published or is no longer needed.

### 6. Query Messages

Find a specific message:
```ruby
Outboxer::Message.find_by_id(id: 1)
# => { id: 1, lock_version: 6, status: "queued" }
```

List all messages (paginated or filtered):
```ruby
Outboxer::Message.list
# => { messages: [{ id: 1, lock_version: 6, status: "publishing" }] }
```

Count current messages by status:
```ruby
Outboxer::Message.count_by_status
# => { queued: 5415, publishing: 1250, published: 2450, failed: 12 }
```

Get historical totals by status:
```ruby
Outboxer::Message.total_by_status
# => { queued: 5415, publishing: 1250, published: 2450, failed: 12 }
```

## 🧠 Design Philosophy

Outboxer follows a minimalist, explicit, and observable design:

| Principle | Description |
|------------|-------------|
| Simple | Each method has a single, idempotent responsibility. |
| Observable | Every transition emits clear metrics and log lines. |
| Reportable | Counters and timestamps are first-class data, not derived. |
| Secure | All mutations require explicit lock_version. |
| Optimised | SQL paths are tuned for FIFO throughput across partitions. |

## 🧮 Message Lifecycle
```
┌────────────┐       ┌─────────────┐       ┌───────────────┐
│   queued   │ ───▶ │  publishing │ ───▶ │   published    │
└────────────┘       └─────────────┘       └───────────────┘
        │                   │
        │                   ▼
        │              ┌──────────┐
        └────────────▶ │  failed  │
                       └──────────┘
```
Every state transition requires a valid lock_version and runs inside a transaction.

## 🧩 Example Integrations

### 🧱 Sidekiq
Preferred pattern
```ruby
Outboxer::Message.publish do |message|
  EventCreatedJob.perform_async(message)
end
```

Alternative manual push
```ruby
Sidekiq::Client.push(
  'class' => EventCreatedJob,
  'args'  => [message],
  'queue' => 'outboxer'
)
```

### 🐇 RabbitMQ (Bunny)
```ruby
Outboxer::Message.publish do |message|
  exchange.publish(message.to_json, routing_key: "events")
end
```

### ☁️ AWS SQS
```ruby
Outboxer::Message.publish do |message|
  sqs.send_message(
    queue_url: ENV["SQS_QUEUE_URL"],
    message_body: message.to_json
  )
end
```

## 🧪 Testing

RSpec example:
```ruby
describe Outboxer::Message do
  it "queues and publishes a message with status transitions" do
    queued = Outboxer::Message.queue(
      messageable_type: "Event",
      messageable_id: "AA5312"
    )

    expect(queued[:status]).to eq("queued")

    published = Outboxer::Message.publish do |message|
      EventCreatedJob.perform_async(message)
    end

    expect(published[:id]).to eq(queued[:id])
    expect(published[:status]).to eq("published")
  end
end
```

## 📊 Monitoring

Outboxer exposes metrics for:

| Metric | Description |
|---------|-------------|
| messages.queued.count | Current number of queued messages |
| messages.published.total | Cumulative published count |
| messages.failed.total | Total failures since start |

Integrate easily with Datadog, Prometheus, or CloudWatch.

## 🧑‍💻 Contributing

Bug reports and pull requests are welcome on GitHub at  
👉 github.com/yourorg/outboxer

## 📜 License

The gem is available as open source under the terms of the MIT License
.

## 💬 Credits

Created and maintained by Adam Mikulasev  
Designed for reliability, observability, and simplicity in distributed systems.

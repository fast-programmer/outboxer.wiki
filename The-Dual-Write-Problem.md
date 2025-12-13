When building event-driven systems, it's common to perform two actions in sequence:

1. Create an event row in the database
2. Queue a background job (or publish a message) to handle the event asynchronously (e.g., using Sidekiq, Kafka, etc.).

This can not be guaranteed however, as transactions can not span different systems

---

## 💥 The Bug

### Example in Ruby

```ruby
# Step 1: Write to DB
event = Event.create!(...)

# 💀 Process crashes here

# Step 2: Write to queue
EventCreatedJob.perform_async(event.id)
```

---

## ❌ What Goes Wrong

- The `Event` is written to the **database**, so your system believes the action occurred.
- But the job is **never enqueued**, due to the crash or failure.
- Result: **inconsistent state**. Your app thinks something happened, but downstream systems never find out.

---

## 🧨 Consequences

- Webhooks aren't fired  
- Emails aren't sent  
- Integrations fall out of sync  
- Data becomes stale or incorrect in other systems

---

## ✅ The Solution: Transactional Outbox Pattern

Wrap both actions into a **single transaction**—but instead of queuing immediately, record the *intent* to publish a message.

```ruby
ActiveRecord::Base.transaction
  event = Event.create!(...)
  Outboxer::Message.create!(messageable: event, status: "queued")
end
```

Then, a background **publisher** process reads from the `outbox_messages` table and reliably publishes messages to Redis/Kafka/etc.

---

## 🔄 How It Works

1. **Begin Transaction**  
2. **Insert the event**  
3. **Insert an `Outboxer::Message` that references the event**  
4. **Commit Transaction**  
5. A **publisher thread** later polls the outbox and publishes messages  
6. Once published, the message is marked as `published` or deleted

---

## ✅ Benefits

- **Atomicity**: Both writes succeed or fail together  
- **Durability**: Messages persist even if the process crashes  
- **Observability**: You can monitor unprocessed messages  
- **Scalability**: Works across multiple services or systems

---

## 📚 Further Reading

- [Confluent: The Dual Write Problem](https://www.confluent.io/blog/dual-write-problem/)  
- [AWS Prescriptive Guidance on Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
```

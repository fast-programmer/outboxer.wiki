# How to Migrate to DDD Event-Driven Architecture with Outboxer

## 1. Define Ubiquitous Language in Bounded Contexts

In Domain-Driven Design, clear language is key.

For example, in the `Accounting` bounded context, a business action like **voiding an invoice** is meaningful. We want to:

- Capture this behavior explicitly
- Represent it clearly in code
- Allow other parts of the system to react without tight coupling

This leads us to a pattern `Accounting::Invoice.void -> Accounting::InvoiceVoidedEvent`.

---

## 2. Define Model, Event, Application Interface and Handler

### Stateless Application Service

Use a service to orchestrate the domain logic:

```ruby
module Accounting
  module InvoiceService
    extend self

    def void(invoice_id:, user_id:, tenant_id:)
      ActiveRecord::Base.transaction do
        invoice = Invoice.find(invoice_id)
        invoice.update!(status: "voided")

        event = Accounting::InvoiceVoidedEvent.create!(
          user_id: user_id,
          tenant_id: tenant_id,
          eventable: invoice,
          body: { invoice_id: invoice.id }
        )

        EventCreatedJob.perform_async(event.id)
      end
    end
  end
end
```

### Event Model

```ruby
class Event < ApplicationRecord
  self.abstract_class = true
end
```

### Specific Event Class

```ruby
module Accounting
  class InvoiceVoidedEvent < Event
    belongs_to :eventable, polymorphic: true
  end
end
```

---

## 3. Define Event Handler

Start with a simple background job that switches on the event type.

```ruby
class EventCreatedJob
  include Sidekiq::Job

  def perform(event_id)
    event = Event.find(event_id)

    case event.type
    when "Accounting::InvoiceVoidedEvent"
      Notifier.send_invoice_voided_email(event.body["invoice_id"])
      Analytics.track_voided_invoice(event.tenant_id, event.body)
    else
      Rails.logger.warn("Unhandled event type: #{event.type}")
    end
  end
end
```

---

## 4. Use Outboxer to Improve Reliability

### The Problem

Queuing a job directly risks race conditions or message loss if the transaction fails:

- Record saves, job fails
- Job enqueued, record rolls back

### The Solution

Use Outboxer to queue messages in the same transaction:

```ruby
module Accounting
  module InvoiceService
    extend self

    def void(invoice_id:, user_id:, tenant_id:)
      ActiveRecord::Base.transaction do
        invoice = Invoice.find(invoice_id)
        invoice.update!(status: "voided")

        event = Accounting::InvoiceVoidedEvent.create!(
          user_id: user_id,
          tenant_id: tenant_id,
          eventable: invoice,
          body: { invoice_id: invoice.id }
        )

        Outboxer::Message.queue(messageable: event)
      end
    end
  end
end
```

### Background Publisher

```ruby
Outboxer::Publisher.publish_messages do |_, messages|
  messages.each do |message|
    EventCreatedJob.perform_async(message.messageable_id)
  end
end
```

---

## Optional: DRY with Callbacks

To reduce boilerplate, use a base event class that auto-queues messages:

```ruby
class Event < ApplicationRecord
  self.abstract_class = true

  after_create do
    Outboxer::Message.queue(messageable: self)
  end
end
```

Now your application service only needs to create the event:

```ruby
Accounting::InvoiceVoidedEvent.create!(
  user_id: user_id,
  tenant_id: tenant_id,
  eventable: invoice,
  body: { invoice_id: invoice.id }
)
```

No need to call `Outboxer::Message.queue` manually.

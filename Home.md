# Outboxer Wiki

1. [Introduction](Introduction)  
   _Why Outboxer exists. Event-driven architecture + DDD + the outbox pattern._

2. [Decoupling with Events](Decoupling-with-Events)  
   _How `Outboxer::Message.queue` helps aggregates emit events without tight coupling._

3. [The Transactional Outbox Pattern](Transactional-Outbox-Pattern)  
   _Why queuing messages in the same transaction matters, and how Outboxer ensures reliability._

---

## Core Concepts
4. [Domain-Driven Design in Rails](Domain-Driven-Design-in-Rails)  
   _Aggregates, value objects, invariants, and bounded contexts—explained with Rails code._

5. [Working with Outboxer::Message](Working-with-Outboxer-Message)  
   _How to queue, structure, and manage messages in your domain models._

6. [Publishing Messages](Publishing-Messages)  
   _How `Outboxer::Publisher.publish_messages` works, and how to handle published events (e.g. with Sidekiq)._

---

## Real-World Usage
7. [Integrating with Your App](Integrating-with-Your-App)  
   _Setup, configuration, and example scripts for real apps._

8. [Modularising a Rails Monolith](Modularising-a-Rails-Monolith)  
   _Using Outboxer + DDD to break up responsibilities across contexts._

9. [Case Study: Accountify](Case-Study-Accountify)  
   _A real example of Outboxer + DDD in production—patterns, lessons, and benefits._

---

## Operations & Support
10. [Monitoring & Web UI](Monitoring-and-Web-UI)  
    _How to mount and use the Outboxer web interface for message visibility._

11. [Testing Strategies](Testing-Strategies)  
    _How to test message queuing and delivery in a safe, fast way._

12. [Troubleshooting & FAQ](Troubleshooting-and-FAQ)  
    _Common issues, message retry logic, race conditions, and gotchas._

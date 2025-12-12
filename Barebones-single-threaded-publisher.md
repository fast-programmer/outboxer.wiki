```ruby

**9. Publish outboxer message(s)**

```ruby
#!/usr/bin/env ruby

require "bundler/setup"
require "outboxer"

environment = ENV["RAILS_ENV"] || "development"

logger = Outboxer::Logger.new($stdout, level: "INFO")

database_config = Outboxer::Database.config(environment: environment, pool: 1)
Outboxer::Database.connect(config: database_config, logger: logger)

publishing = true

Signal.trap("INT") { publishing = false }
Signal.trap("TERM") { publishing = false }

while publishing
  published = Outboxer::Message.publish do |message|
    logger.info(
      "Publishing outboxer message " \
      "messageable_type=#{message[:messageable_type]} " \
      "messageable_id=#{message[:messageable_id]}"
    )

    # TODO: publish message here
  end

  if publishing && !published
    sleep 5
  end
end
```
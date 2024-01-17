# Sidekiq Publisher Documentation

## Overview
`bin/sidekiq_publisher` provides the necessary boilerplate to publish each outboxer message to a sidekiq job.

## Usage
```shell
bin/sidekiq_publisher [options]
```

### Options
- `-e`, `--environment ENVIRONMENT`: Set the script's runtime environment (default: `development`).
- `-d`, `--db_config_path PATH`: Specify the path to `config/database.yml`, which contains the database configuration (default: `../config/database.yml`).
- `-t`, `--threads_max NUMBER`: Set the maximum number of worker threads (default: `5`). This determines how many jobs can run concurrently.
- `-q`, `--queue_max NUMBER`: Define the maximum number of items that can be queued (default: `5`).
- `-p`, `--poll INTERVAL`: Set the polling interval in seconds. This is the frequency at which the script checks for new jobs when the queue is full or empty (default: `1`).
- `-r`, `--redis_url URL`: URL of the Redis server (default: `redis://localhost:6379/0`). This is where the jobs are queued.
- `-l`, `--log_level LEVEL`: Set the log level. Valid options are `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL` (default: `ERROR`).

## Example
To start the Sidekiq Publisher with a development environment, a specific database configuration, a queue size of 5, 5 worker threads, a polling interval of 1 second, a Redis server running on `localhost` on port `6379`, and a log level of `DEBUG`, the command would be:

```shell
bin/sidekiq_publisher \
  --environment=development \
  --db_config_path=config/database.yml \
  --queue_max=5 \
  --threads_max=5 \
  --poll=1 \
  --redis_url=redis://localhost:6379/0 \
  --log_level=DEBUG

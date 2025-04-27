# Usage

    bin/outboxer_publisher [options]

# Options

| Short | Long | Argument | Default | Description |
|:-----:|:--------|:---------|:-------|:--------|
| `-b` | `--buffer-size` | Integer | 100 | Maximum number of messages to buffer for publishing |
| `-c` | `--concurrency` | Integer | 1 | Number of worker threads reading messages from buffer |
| `-t` | `--tick-interval` | Float (seconds) | 0.1 | Base sleep interval used for responsive shutdown and polling |
| `-p` | `--poll-interval` | Float (seconds) | 5.0 | How often to poll the database when no messages are available |
| `-a` | `--heartbeat-interval` | Float (seconds) | 5.0 | How often to update publisher metrics and check system status |
| `-s` | `--sweep-interval` | Float (seconds) | 60.0 | How often to delete old published messages |
| `-r` | `--sweep-retention` | Float (seconds) | 86400.0 | Retention period for published messages before they are eligible for deletion (default 1 day) |
| `-w` | `--sweep-batch-size` | Integer | 1000 | Number of published messages to delete per sweep |
| `-l` | `--log-level` | Integer | 1 | Log verbosity level (e.g., 0 = DEBUG, 1 = INFO, etc.) |
| `-e` | `--environment` | String | development | Application environment (development, staging, etc.) |
| `-C` | `--config` | String (path) | config/outboxer.yml | Path to YAML configuration file |
| `-V` | `--version` | - | - | Print Outboxer version and exit |
| `-h` | `--help` | - | - | Show help message and exit |

# Examples

Publish messages from a custom buffer size using 5 worker threads:

    bin/outboxer_publisher -buffer-size 500 -concurrency 5

Use a custom config file:

    bin/outboxer_publisher -C config/outboxer_override.yml

Enable more frequent deletion of published messages:

    bin/outboxer_publisher --sweep-interval 30 --sweep-retention 3600

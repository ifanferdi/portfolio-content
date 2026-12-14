---
{"slug":"rabbitmq-worker-failures","title":"What happens when a RabbitMQ worker fails?","summary":"Using replicas and retries to keep background jobs moving.","categorySlug":"case-study","publishedAt":"2026-11-20","projectSlugs":["rabbitmq-worker-reliability"]}
---
## Problem

When a worker stops, queued jobs can wait for processing. Some jobs can also fail repeatedly.

## Solution

I scaled worker replicas and configured retry handling through a dead-letter queue, with up to three attempts before logging persistent failures.

![Queued messages flow from a producer through a queue to a worker, retry up to three times, and move to a dead-letter queue when they keep failing.](assets/files/rabbitmq-retry-flow.svg)

*Retry handling moves messages that fail three times to a dead-letter queue.*

## Result

Another replica can process jobs if a worker goes down. Messages that exhaust their attempts can be traced in the logs.

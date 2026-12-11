# TeamSync

A real-time team collaboration app (mini Trello + Slack) built with microservices, microfrontends and AWS.

## Structure (planned)

```
apps/        shell · board · chat
services/    auth · core · chat · notification · file
packages/    shared
lambdas/     thumbnail
infra/       nginx · k8s · aws · k6
```

## Ports

Gateway 8080 · Auth 4001 · Core 4002 · Chat 4003 · Notification 4004 · File 4005 · Shell 5000 · Board 5001 · Chat UI 5002 · Postgres 5432 · Redis 6379 · RabbitMQ 5672/15672 · Floci 4566

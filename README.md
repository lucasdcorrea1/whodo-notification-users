# whodo-notification-users

[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

User notifications microservice scaffold for the **Whodo** SaaS platform. This repository is a placeholder for the upcoming notification subsystem — push notifications, in-app messages, and email/SMS fan-out for platform users.

> Part of the [Whodo](https://whodo.com.br/) microservices suite. Implementation pending.

## Status

This repo currently contains only the placeholder README. It exists to reserve the namespace and CI plumbing for when the notification subsystem is built out.

## Planned scope

When implementation lands, this service is expected to:

- Fan out platform events to user-facing notification channels (in-app, push, email).
- Maintain per-user notification preferences and delivery state.
- Integrate with the rest of the Whodo microservices via the platform's message bus.

## Author

**Lucas Damas Correa**
- GitHub: [@lucasdcorrea1](https://github.com/lucasdcorrea1)
- LinkedIn: [lucas-damas](https://www.linkedin.com/in/lucas-damas/)

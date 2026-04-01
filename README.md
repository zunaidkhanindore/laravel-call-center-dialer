# Laravel Call Center Dialer

A starter architecture/specification for a **Laravel 10+** call center dialer platform.

## Core Modules

- Admin & Agent authentication (RBAC)
- Auto / manual call dialing simulation (API-driven)
- Real-time call status (Livewire, optional WebSockets/Pusher)
- Call logs with filters (date, agent, status)
- Reporting dashboard (calls/day, success rate)
- Lead management (CSV upload + assignment)
- REST API (Sanctum) for call logs and reporting

## Suggested Stack

- Laravel 10+
- MySQL 8+
- Laravel Livewire
- Laravel Sanctum
- Optional: Pusher/WebSockets

## Domain Model

Primary tables:

- `users`
- `roles`
- `permissions`
- `leads`
- `calls` (`pending`, `connected`, `failed`)
- `call_logs`

See full schema in [`database/schema.sql`](database/schema.sql).

## API Surface (proposed)

See [`docs/api.md`](docs/api.md).

## Build Order

See implementation checklist in [`docs/implementation-plan.md`](docs/implementation-plan.md).

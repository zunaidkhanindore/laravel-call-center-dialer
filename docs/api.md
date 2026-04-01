# API Specification (Sanctum)

Base URL: `/api/v1`

## Auth

- `POST /login`
- `POST /logout`
- `GET /me`

## Leads

- `GET /leads`
  - filters: `status`, `assigned_agent_id`, `search`, `page`
- `POST /leads`
- `GET /leads/{id}`
- `PUT /leads/{id}`
- `POST /leads/import-csv`
- `POST /leads/{id}/assign`

## Calls

- `GET /calls`
  - filters: `date_from`, `date_to`, `agent_id`, `status`, `dial_mode`
- `POST /calls/dial/manual`
- `POST /calls/dial/auto`
- `GET /calls/{id}`
- `PATCH /calls/{id}/status`

## Call Logs

- `GET /call-logs`
  - filters: `date_from`, `date_to`, `agent_id`, `status`, `call_id`
- `GET /call-logs/{id}`

## Reporting

- `GET /reports/summary`
  - returns: total calls, connected calls, failed calls, success_rate
- `GET /reports/calls-per-day`
- `GET /reports/agents/performance`

## Response Conventions

- Success: `{ "data": ..., "meta": ... }`
- Error: `{ "message": "...", "errors": { ... } }`

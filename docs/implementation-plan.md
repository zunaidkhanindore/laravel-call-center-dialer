# Implementation Plan

## 1) Bootstrap

1. Create Laravel app (`laravel new` / `composer create-project`)
2. Configure `.env` for MySQL + queue + broadcast
3. Install Sanctum + Livewire

## 2) RBAC

1. Add roles/permissions schema
2. Seed default roles: `admin`, `agent`
3. Protect endpoints with policies / middleware

## 3) Lead Management

1. CRUD leads
2. CSV import job + validation
3. Assignment workflow to agents

## 4) Dialing Simulation

1. Manual dial endpoint (single lead)
2. Auto dial endpoint (next pending assigned lead)
3. Simulate connection outcome with job/queue

## 5) Real-time Status

1. Broadcast call status updates
2. Livewire dashboard for agents
3. Optional WebSockets/Pusher deployment config

## 6) Logs & Reporting

1. Call log timelines + filters
2. KPI cards (calls/day, success rate)
3. Agent-level productivity report

## 7) QA & Hardening

1. Feature tests for API auth/permissions
2. Validation + rate limiting
3. Audit trail and observability

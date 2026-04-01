# Renova — Universal AI Receptionist (Voice, Chat, SMS)

Renova is a universal AI receptionist that operates across **voice calls, chat, and SMS** to handle inquiries, drive sales, manage follow-ups, resolve support/complaints, and execute business-defined workflows.

This project is designed to be **industry-agnostic** by modeling any business with a consistent set of entities (e.g., tenant/location, offerings, orders, tasks, workflows) and enforcing production-grade safety and reliability constraints for real-world actions.

## What it does (high level)

- **Voice workflow “squad”**: triage → order flow / inquiry-support flow / human handoff
- **Deterministic tool execution** for any real-world changes (orders, bookings, updates)
- **Commitment Protocol** for high-stakes actions: summarize → explicit confirmation → idempotent confirm tool → reconfirm
- **Separation of knowledge vs truth**
  - **Static/Reference Knowledge** (for speaking)
  - **Operational Truth** (for committing)
- **Integrations are downstream**: confirmed internal state is canonical; external sync mirrors it
- **Realtime visibility** with a polling fallback for reliability

## Technical highlights (what’s interview-relevant)

- **Tool execution layer** with standardized tool responses, audit logs, error recovery hints, and idempotency
- **Workflow templates** (phase + step guidance, phase-scoped tools) to keep agent behavior bounded and predictable
- **Multi-tenant + tenant/location scoping** so behavior and tool access match business configuration
- **Background processing** for long-running and retryable work (follow-ups, analysis, scheduling, etc.)

## Tech stack

- **Backend**: FastAPI (Python)
- **DB**: PostgreSQL (+ pgvector)
- **Cache / broker**: Redis
- **Workers**: Celery + Celery Beat
- **Realtime**: WebSockets
- **Voice**: Vapi/Twilio-style webhook-driven voice runtime (provider-based)
- **LLM / agents**: Groq + type-safe agent layer

## Source code access

This is a **private project**. The source code is not publicly available.

If you’re a recruiter/hiring manager and would like access to the original repository, email **`contact.nirmankhadka@gmail.com`** and I can provide an invite upon request.


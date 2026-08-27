# Multi-Agent AI Customer Service System — WhatsApp Automation

An AI-powered multi-agent system that runs entirely inside WhatsApp, capable of understanding customer messages, routing them intelligently across specialized agents, and handling bookings, lead capture, and support questions — with a human safety net built in.

> **Note:** The production workflow (n8n JSON) is not publicly available. This repository documents the architecture, implementation approach, and design decisions of the project for portfolio purposes.

## What It Can Do

💬 Understand and classify incoming WhatsApp messages
🧭 Route each conversation to the right specialized agent automatically
📅 Book appointments and check calendar availability in real time
🧾 Capture and update lead/customer data without creating duplicates
📚 Answer support questions using a private knowledge base (RAG)
🧑‍💼 Escalate sensitive or unclear conversations to a human agent
🚨 Detect failures anywhere in the system and alert the team instantly

## 1. The Problem

Businesses that rely on WhatsApp for customer contact usually end up with a single generic chatbot — one that struggles to switch between fundamentally different tasks. Answering an FAQ, checking calendar availability, and capturing lead data each require different logic, different data sources, and different failure modes. Cramming all of that into one prompt makes the assistant unreliable, and when the AI can't handle a request, the conversation often just dies with no fallback.

## 2. The Solution

I designed and built a multi-agent orchestration system where a **Supervisor Agent** classifies every incoming message and hands it off to a specialized sub-agent built for that exact job:

- A **Knowledge Base agent** that answers only from a private, versioned document store — never guesses.
- A **Booking agent** that separates "understanding what the customer wants" from "actually touching the calendar," so an AI misunderstanding can never double-book a slot.
- A **CRM agent** that captures and updates lead data using deterministic deduplication, not AI judgment.
- A **Human Escalation path** that is the default fallback whenever the system isn't confident — the assistant fails safely instead of guessing.
- A **global error-handling layer**, wired into every agent, that alerts the team and hands the customer to a human the moment anything breaks.

## 3. Architecture

A simplified architecture diagram is available in:
`docs/architecture.png`

Design principles behind this flow:

- **Deterministic routing, not AI improvisation** — the Supervisor uses an AI classifier for intent detection, but the actual routing decision runs through explicit switch logic, so behavior is predictable and testable.
- **Separation of "understand" and "act"** — every sub-agent that touches an external system (calendar, spreadsheet) extracts structured data with AI first, then hands off to deterministic nodes for the actual write operation. The AI never directly executes an irreversible action.
- **Fail-safe by default** — anything the Supervisor can't classify confidently, or anything that errors anywhere in the pipeline, routes to a human. There's no silent failure state.
- **Agents as isolated, reusable sub-workflows** — each specialized agent is a self-contained workflow triggered only by the Supervisor, making it possible to test, version, and improve each one independently.

## 4. Tech Stack

`n8n` • `LLM Agent (Gemini)` • `Structured Output Parsing` • `Vector Database / RAG (Supabase)` • `Embeddings (OpenAI)` • `Google Calendar API` • `Google Sheets API` • `WhatsApp Business API` • `Telegram (alerting)` • `Global Error Workflow`

## 5. Key Engineering Challenges

- **Keeping the AI out of irreversible actions** — designing the booking flow so the agent only ever proposes structured data, while conflict checks and calendar writes happen through explicit, deterministic nodes.
- **Preventing duplicate leads** — using upsert logic keyed on a stable identifier (phone number) instead of trusting the AI to recognize "is this a returning customer."
- **Designing a safe default** — making sure any ambiguous, sensitive, or misclassified message ends up with a human rather than an AI guess, without slowing down the common cases.
- **System-wide observability** — wiring every sub-agent into one shared error-handling workflow, so a failure anywhere in a five-workflow system produces one clear alert instead of five different silent failures.
- **Keeping the RAG agent honest** — constraining the knowledge base agent to answer strictly from retrieved documents, so it doesn't hallucinate policies or pricing.

## 6. Results

Replaced what would otherwise require a human triaging every WhatsApp message — reading it, deciding what it needs, and manually checking a calendar or spreadsheet — with a self-routing system that handles support questions, bookings, and lead capture automatically, and only interrupts a human when the conversation genuinely needs one.

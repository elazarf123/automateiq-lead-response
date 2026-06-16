# AutomateIQ — Real Estate Lead Response System

> **60-second AI-powered lead intake, classification, and response for real estate agents — built on Make.com and Claude Sonnet 4.6**

---

## Overview

AutomateIQ is a production-grade automation pipeline that intercepts inbound buyer leads the moment they arrive, classifies intent and priority using Claude AI, drafts a personalized agent-voice reply, and either auto-sends it or routes it to a human reviewer — all within seconds of the lead submitting a form.

Built for real estate agents who lose deals to slow response times, the system eliminates the manual bottleneck between a lead's first inquiry and first contact. Every lead is logged to a Google Sheets audit trail regardless of routing path, giving agents full visibility without extra effort.

---

## Key Features

- **Sub-60-second response** — webhook-triggered, no polling delay
- **AI intent classification** — detects showing requests, price inquiries, financing questions, competitor agent involvement, spam, and more
- **Lead priority scoring** — hot / warm / cold, assigned by Claude based on urgency signals
- **Human-in-the-loop routing** — sensitive or complex leads are held for agent review via Slack; clean leads are auto-handled
- **Full audit log** — every lead and every AI decision is written to Google Sheets
- **Graceful error handling** — Claude API failures resume the scenario without data loss
- **Credential isolation** — every third-party connection uses a scoped, named token; no secrets in scenario logic

---

## Architecture

```
Inbound Lead
     │
     ▼
┌─────────────────────────────┐
│  Module 1 · Webhook Trigger │  automateiq-lead-intake
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  Module 2 · Claude Sonnet   │  Model: claude-sonnet-4-6
│  4.6 (AI Classification)    │  Max tokens: 1024
│                             │
│  JSON output schema:        │
│  { intent, lead_priority,   │
│    reply_text,              │
│    suggested_showing_slot,  │
│    internal_note,           │
│    needs_human_review }     │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│  Module 5 · Router          │  branches on needs_human_review
└──────┬──────────────────────┘
       │
       ├─── needs_human_review = TRUE → Slack alert + Google Sheets log
       │
       └─── needs_human_review = FALSE → Gmail auto-send + Slack notification + Google Sheets log
```

### Module Reference

| ID | Module | Purpose |
|----|--------|---------|
| 1 | CustomWebHook | Receives lead data from website/CRM form |
| 2 | anthropic-claude:createAMessage | AI classification + reply drafting |
| 3 | slack:CreateMessage | Slack alert for leads needing human review |
| 4 | google-sheets:addRow | Audit log — human-review path |
| 5 | BasicRouter | Routes on needs_human_review flag |
| 6 | slack:CreateMessage | Slack confirmation for auto-handled leads |
| 7 | google-sheets:addRow | Audit log — auto-handle path |
| 9 | google-email:sendAnEmail | Fires the AI-drafted reply to the lead |
| 10 | builtin:Resume | Error recovery on Claude API failure |

---

## AI Decision Schema

```json
{
  "intent": "schedule_showing | ask_question | price_inquiry | financing_question | working_with_other_agent | not_serious | spam_or_abuse | other",
  "lead_priority": "hot | warm | cold",
  "reply_text": "The email body written in agent voice",
  "suggested_showing_slot": "Wednesday 5:30pm | Saturday 11am | either | none",
  "internal_note": "One-sentence private note for the agent only",
  "needs_human_review": true
}
```

### Lead Priority Guide

| Priority | Signal |
|----------|--------|
| **Hot** | Wants to schedule, mentions pre-approval, asks about offers, tight timeline |
| **Warm** | Engaged and curious, asking questions, no urgency signals |
| **Cold** | Vague, browsing, no specific question |

---

## Prerequisites

- [Make.com](https://make.com) — any paid plan for instant webhooks
- [Anthropic](https://console.anthropic.com) — Claude API key (claude-sonnet-4-6)
- [Slack](https://slack.com) — workspace with a #leads channel
- [Google Workspace](https://workspace.google.com) — Sheets and Gmail access
- A lead intake source that can POST to a webhook URL

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Automation platform | Make.com |
| AI inference | Anthropic Claude Sonnet 4.6 |
| Team notifications | Slack |
| Audit logging | Google Sheets |
| Email delivery | Gmail |
| Trigger mechanism | Make.com Custom Webhook (instant) |

---

## Security Practices

- Every service uses a separate, scoped connection — no API keys in scenario logic
- Anthropic API key stored only in the Make.com connection vault
- Webhook URL contains a unique unguessable token — treat as a secret
- Lead PII transmitted only to Google Sheets and Gmail; Slack messages omit email addresses

---

*Built by Elazar Ferrer — AI automation systems for real estate professionals.*

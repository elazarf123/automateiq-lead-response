# AutomateIQ — AI Lead Response for Real Estate Agents

> **Status:** Pre-revenue. Live system. Actively seeking 1–2 founding partner agents for a free 60-day pilot.

An AI-powered lead response system built on Make.com that responds to every inbound real estate lead in the agent's exact voice — 24 hours a day, 7 days a week. No templates. No bots. Voice-trained AI that sounds like you.

---

## What It Does

Every new lead (from Zillow, Realtor.com, your site, or referrals) receives a personalized reply within minutes — even at midnight on a Sunday.

- **Responds to every lead within minutes** — even at midnight on a Sunday
- **Qualifies intent and flags hot leads** for your personal follow-up via Slack
- **Logs every interaction** automatically to a Google Sheet you review each morning
- **Nothing changes about how you work** — it runs entirely in the background

---

## Tech Stack

| Component | Tool |
|-----------|------|
| Automation backbone | Make.com (formerly Integromat) |
| AI response engine | OpenAI GPT-4 |
| Lead intake | Webhook (Zapier-compatible) |
| Hot lead alerts | Slack |
| Interaction logging | Google Sheets |
| Voice calibration | Custom system prompt (per agent) |

---

## How It Works

```
Inbound Lead
     ↓
Make.com Webhook
     ↓
AI generates personalized response (agent's voice)
     ↓
Response sent to lead
     ↓
Hot lead? → Slack alert to agent
     ↓
All interactions → Google Sheet log
```

---

## Files in This Repo

| File | Description |
|------|-------------|
| `README.md` | This file — project overview |
| `SYSTEM_PROMPT_TEMPLATE.md` | Generic Make.com AI system prompt with placeholders |
| `SETUP_GUIDE.md` | Step-by-step onboarding guide (target: new agent live in <10 min) |

---

## Founding Partner Pilot

Looking for 1–2 solo real estate agents who:
- Are getting inbound leads (Zillow, Realtor.com, their site, referrals)
- Respond manually and know they're missing leads after hours or on weekends
- Are willing to give direct, honest feedback when something isn't working

**The deal:** Free for 60 days. I handle all setup. If the results are real, I ask for a case study (you approve every word). If not, you've lost maybe an hour of setup time.

**Book a 15-min call:** [calendly.com/elazarferrer/automateiq-demo](https://calendly.com/elazarferrer/automateiq-demo)

**Landing page:** [AutomateIQ on Notion](https://www.notion.so/AutomateIQ-AI-Lead-Response-for-Real-Estate-Agents-360b2a1c049a804e8de6d2616fc8c77c)

---

## Built By

Elazar Ferrer — [elazarferrer1@gmail.com](mailto:elazarferrer1@gmail.com) | [github.com/elazarf123](https://github.com/elazarf123)

*Built from scratch over several months. This is the real thing, not a template resell.*

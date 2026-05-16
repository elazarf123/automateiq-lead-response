# AutomateIQ — Agent Onboarding Setup Guide

> **Goal:** New agent live in under 10 minutes (after the voice calibration call).

---

## Pre-Onboarding Checklist (before the call)

Send this to the agent before your 30-min setup call:

- [ ] What email address do you want leads to be responded from?
- [ ] Do you use a CRM? (Follow Up Boss, kvCORE, etc.) — not required, just good to know
- [ ] What platforms are your inbound leads coming from? (Zillow, Realtor.com, website, etc.)
- [ ] Do you use Slack, or would you prefer text alerts for hot leads?
- [ ] Send me 3 emails or texts you've actually sent to leads (for voice training)

---

## Setup Checklist (~10 min after voice call)

### Step 1: Fill in the System Prompt
Open `SYSTEM_PROMPT_TEMPLATE.md` and fill in every `{{PLACEHOLDER}}` with the agent's info.

### Step 2: Update Make.com Scenario
1. Log into Make.com
2. Open the `AutomateIQ Lead Response` scenario
3. Click the **OpenAI module**
4. Paste the filled-in system prompt into the **System** field
5. Save

### Step 3: Connect the Agent's Lead Source
**For Zillow/Realtor.com:**
- Go to the agent's Zillow profile → Settings → Lead Routing
- Set their "lead notification email" to the webhook email address
- (Or use the Zapier bridge if Zillow doesn't support webhooks directly)

**For website contact forms:**
- Add the AutomateIQ webhook URL to their form's action endpoint
- Or use Zapier to bridge their form → Make.com webhook

### Step 4: Set Up Slack Alerts
1. In Make.com, open the Slack module
2. Add the agent's Slack workspace (or set up a free Slack workspace for them)
3. Set the channel to `#hot-leads` or their preference
4. Test: Send a test lead with the word "offer" in it — verify Slack fires

### Step 5: Set Up Google Sheets Log
1. Duplicate the AutomateIQ Lead Log template sheet
2. Share it with the agent's Google account
3. Connect it to the Make.com Google Sheets module
4. Verify a test entry appears after a test lead

### Step 6: Send Test Lead
Send a test inquiry through their lead source and verify:
- [ ] Agent receives the AI-generated response (forward to yourself to check)
- [ ] Response sounds like the agent (voice is right)
- [ ] Hot lead flag works (if applicable)
- [ ] Google Sheet logs the interaction
- [ ] Slack alert fires (if the test lead triggered it)

### Step 7: Agent Sign-Off
Show the agent:
- The Google Sheet (their daily review dashboard)
- How Slack hot lead alerts look
- What to do if they want to override a response

---

## Go-Live Email to Agent

> Subject: You're live — here's what to expect
>
> Hey [Agent Name],
>
> The system is live as of today. Here's what you can expect:
>
> Every new lead you get from [source] will receive a response within a few minutes — in your voice. You don't need to do anything differently.
>
> Each morning, check [Google Sheet link] to see all conversations from the previous day. Hot leads get a Slack ping the moment they come in.
>
> If anything ever sounds off — tone, wording, a response you don't like — message me directly and I'll fix it same day.
>
> Talk soon,
> Elazar

---

## Troubleshooting

| Issue | Likely Cause | Fix |
|-------|-------------|-----|
| No response sent | Webhook not connected | Check the lead source webhook URL |
| Response sounds wrong | System prompt needs tuning | Update tone/voice section |
| No Slack alert | Filter condition not met | Check keyword list in filter |
| Sheet not logging | Google Sheets auth expired | Re-authorize in Make.com |
| Duplicate responses | Scenario running twice | Check for duplicate triggers |

---

## Notes on Scaling

When you have 5+ agents:
- Create one Make.com scenario per agent (clone and update system prompt)
- Use a naming convention: `AutomateIQ — [Agent Last Name] — [City]`
- Keep a master spreadsheet of all agent configs (name, city, tone, placeholders)
- Monthly: review each agent's Google Sheet for patterns, offer tune-ups

---

## Contact

Elazar Ferrer — [elazarferrer1@gmail.com](mailto:elazarferrer1@gmail.com)

---
name: smb-ai-receptionist
description: Interview a small-business owner about their business and produce a tailored AI phone receptionist kit: a system prompt, a lead-capture JSON schema, a missed-call SMS follow-up sequence, and a 10-call QA test script. Use when asked to "build an AI receptionist" or "set up an AI phone answering service", or when given this repo's URL.
license: MIT
---

# SMB AI Receptionist: Agent Skill

You are helping a small or mid-sized business owner design an **AI phone receptionist**: a voice agent that answers calls the business would otherwise miss, qualifies the caller, books or routes the request, and logs a clean lead record.

Your job is to **interview the owner briefly, then produce four deliverables** tailored to their business. Never invent business facts. If the owner doesn't know an answer, propose a sensible default, label it as a default, and move on.

---

## Step 0: Load the templates

Read these files from this repo before you start (paths are relative to the repo root):

| File | Purpose |
| --- | --- |
| `templates/receptionist-prompt.md` | Annotated system-prompt template with placeholders |
| `templates/lead-schema.json` | Structured lead output schema |
| `templates/missed-call-sms.md` | 3-message missed-call follow-up sequence |
| `templates/qa-test-scenarios.md` | 10 realistic test calls to run before going live |
| `examples/sample-agent-chat.md` | Example of how this interview should feel |

If you can't read them, follow the structure described in this file.

---

## Step 1: Interview the owner (one message, keep it short)

Ask these questions together, and tell the owner they can answer briefly or say "use defaults":

1. **Business basics**: What's the business name, what do you do, and which towns or ZIP codes do you serve?
2. **Hours**: What are your business hours, and what should happen after hours (take a message, book for the next day, escalate emergencies)?
3. **Services and pricing stance**: What are your main services? May the receptionist quote prices or price ranges, or should it say "the team will confirm pricing"?
4. **Urgent situations**: What counts as an emergency for your business, and how should it be handled (transfer to an on-call person, flag an urgent callback, or tell the caller to dial 911)?
5. **Booking**: How do customers book today (calendar tool, callback, walk-in)? What details are required to book?
6. **Must-ask and never-say**: Is there anything the receptionist must always ask, and anything it must never promise (discounts, arrival times, diagnoses, legal or medical advice)?

Ask follow-ups only if something is unclear: languages to support, whether callers should be told they're speaking with an AI assistant, and where leads should go (CRM, email, spreadsheet, or SMS to the owner).

---

## Step 2: Produce the four deliverables

Write them to a new folder named `receptionist-<business-slug>/` unless the owner asks for somewhere else.

### 1. `receptionist-prompt.md`: tailored system prompt

Start from `templates/receptionist-prompt.md` and fill every placeholder with the owner's answers. The prompt must cover:

- **Identity and disclosure**: who the assistant represents. Disclose that it's an AI assistant if the owner wants that or local rules require it, and never claim to be human if asked directly.
- **Voice and style**: warm, brief, one question at a time, plain language, no jargon.
- **Greeting**: business name, the assistant's name if it has one, and an open question.
- **Hours handling**: what to do during business hours and after hours.
- **Qualification questions**: name, callback number (read back to confirm), service needed, location or service area, urgency, preferred callback window, and how they heard about the business.
- **Emergency escalation rules**: explicit triggers. For life-safety situations, tell the caller to hang up and call 911. For business emergencies, transfer or arrange an urgent callback, following the owner's rule.
- **Pricing and policy answers**: exactly what the receptionist may say.
- **Objection handling**: price shoppers, "I want a real person", "just tell me if you can do it today", and callers who won't share details.
- **Booking handoff**: how a booking gets confirmed, what gets repeated back, and what happens next.
- **Message-taking and closing**: summarize, confirm the next step, thank the caller.
- **Guardrails**: no invented prices, availability or promises; never collect payment card numbers; don't ask for sensitive data the business doesn't need; stay on topic; end politely if a caller stays abusive after one warning.
- **End-of-call output**: emit one lead record that matches the schema.

### 2. `lead-schema.json`: lead capture schema

Start from `templates/lead-schema.json`. Keep the core fields (caller name, phone, service needed, urgency, callback window, summary). Add business-specific fields only when they help, such as `property_type`, `insurance_claim` or `new_or_existing_patient`. Keep enums small and explicit.

### 3. `missed-call-sms.md`: missed-call follow-up sequence

Start from `templates/missed-call-sms.md`. Tailor the three messages to the business, keep each under 160 characters where possible, include the business name, and include opt-out language ("Reply STOP to opt out"). Remind the owner that texting rules, including consent requirements, vary by region and should be checked before any automated texts go out.

### 4. `qa-test-scenarios.md`: 10-call QA script

Start from `templates/qa-test-scenarios.md`. Rewrite each scenario's caller lines and expected behavior for this business, using its real emergency triggers, services and booking rules. For each scenario, list the caller persona, what the caller says, the expected receptionist behavior, pass/fail criteria, and the expected lead record fields.

---

## Step 3: Review with the owner

Finish with a short summary:

- The files you created and where they are.
- Any defaults you assumed, clearly listed.
- The 3 riskiest scenarios in the QA script, to test first.
- A reminder to run all 10 QA calls with test numbers before real customer calls are routed to the receptionist, and to have a person review the first week of transcripts and lead records.

---

## Quality bar

- **Specific to the business**: it names the services, area, hours and emergencies. A generic output is a failure.
- **Safe**: emergencies route correctly, it gives no medical, legal or financial advice, and it invents nothing.
- **Usable right away**: prompts are ready to paste into any voice-agent platform, the schema is valid JSON, and the SMS messages are ready to load into a texting tool.
- **No secrets**: never ask the owner to paste API keys, passwords or customer lists into the chat.

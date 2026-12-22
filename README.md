<p align="center">
  <img src="assets/cover.png" alt="SMB AI Receptionist Kit by Limitless Technology Co" width="100%" />
</p>

# SMB AI Receptionist Kit

An open-source starter kit for small and mid-sized businesses that want an AI phone receptionist to answer missed calls, qualify callers and capture clean leads. Paste this repo into Claude Code, Cursor or Codex, answer a few questions about your business, and get a tailored receptionist prompt, lead schema, missed-call text sequence and QA test script in about 5 minutes.

MIT licensed · Works with any voice-agent platform · No accounts or API keys required

---

## How it works

```mermaid
flowchart LR
    A[Caller dials<br/>your business] --> B{Answered by<br/>your team?}
    B -- Yes --> Z[Normal call]
    B -- No / overflow / after hours --> C[AI receptionist<br/>answers]
    C --> D[Greet and qualify<br/>name · number · need · location · urgency]
    D --> E{What kind<br/>of call?}
    E -- Life safety --> F[Direct caller<br/>to 911]
    E -- Business emergency --> G[Transfer to on-call<br/>or urgent callback]
    E -- Routine --> H[Book or schedule<br/>a callback]
    E -- Spam --> I[End politely]
    F --> J[(Lead record<br/>lead-schema.json)]
    G --> J
    H --> J
    I --> J
    J --> K[Your CRM, inbox<br/>or spreadsheet]
    B -. Missed entirely .-> L[Missed-call SMS<br/>follow-up sequence]
    L --> K
```

---

## Lazy start (3 steps)

1. **Paste this repo into your coding agent.**
   ```text
   Use https://github.com/trademaster7777/smb-ai-receptionist-kit
   Build an AI receptionist for my [HVAC / plumbing / dental / law firm] business.
   ```
2. **Answer the agent's questions** about your business: name and service area, hours, services and pricing stance, emergencies, booking, and anything it must never promise.
3. **Get your tailored kit** in `receptionist-<your-business>/`:
   - `receptionist-prompt.md`: ready to paste into your voice-agent platform
   - `lead-schema.json`: one structured record per call
   - `missed-call-sms.md`: 3-message follow-up sequence
   - `qa-test-scenarios.md`: 10 test calls to run before going live

Prefer to do it by hand? Copy the files in [`templates/`](templates/) and replace every `{{PLACEHOLDER}}`.

---

## What's inside

| File | What it gives you |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The agent skill: interview flow, deliverables and quality bar for Claude Code, Cursor or Codex |
| [`templates/receptionist-prompt.md`](templates/receptionist-prompt.md) | Annotated system prompt: greeting, hours, qualification, emergency escalation, objection handling, booking handoff, guardrails |
| [`templates/lead-schema.json`](templates/lead-schema.json) | JSON Schema for a structured lead record (caller, phone, service, urgency, callback window, outcome, summary) |
| [`templates/missed-call-sms.md`](templates/missed-call-sms.md) | 3-message missed-call text sequence with opt-out language and an after-hours variant |
| [`templates/qa-test-scenarios.md`](templates/qa-test-scenarios.md) | 10 realistic test calls (angry caller, after-hours emergency, price shopper, spam, prompt injection and more) plus a test log |
| [`examples/sample-agent-chat.md`](examples/sample-agent-chat.md) | A full sample session showing the interview and the output |
| [`assets/cover.png`](assets/cover.png) | Cover image |
| [`LICENSE`](LICENSE) | MIT License |

---

## Sample agent conversation

> **You:** Here's a repo: https://github.com/trademaster7777/smb-ai-receptionist-kit. Build an AI receptionist for my HVAC business.
>
> **Agent:** I'll use the SMB AI Receptionist skill in that repo. To tailor the kit, a few quick questions: What's the business name and service area? What are your hours, and what should happen after hours? Can I quote prices? What counts as an emergency? How do customers book?
>
> **You:** Maple Street Heating & Air, Springfield area. Mon–Fri 8–5. Don't quote prices. No heat in winter is an emergency: send it to our on-call tech.
>
> **Agent:** Done. I created `receptionist-maple-street-heating-air/` with your prompt, lead schema, SMS follow-ups and 10 HVAC test calls. Test the after-hours no-heat call, the gas-smell call and the price shopper first.

Full version: [`examples/sample-agent-chat.md`](examples/sample-agent-chat.md)

---

## Before you go live

- Run all 10 QA calls from a test number before routing real customer calls.
- Decide whether callers should be told they're speaking with an AI assistant, and check the disclosure and call-recording rules in your area.
- Check texting consent rules before turning on automated missed-call texts.
- Have a person review the first week of transcripts and lead records.

---

## License

[MIT](LICENSE) © 2026 Daniel Gavrilov / Limitless Technology Co. Use it, adapt it, ship it.

---

<p align="center">
  Built by <strong>Daniel Gavrilov</strong> at <a href="https://limitlesstechco.com"><strong>Limitless Technology Co</strong></a><br/>
  Want us to build this and wire it live into your phone line and CRM? Reach out at <a href="https://limitlesstechco.com">limitlesstechco.com</a>.
</p>

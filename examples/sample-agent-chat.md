# Sample Agent Chat

This is what a session looks like after you paste this repo's URL into Claude Code, Cursor or Codex. The business below is **fictional** and used only to show the flow.

---

**You**

> Here's a repo: https://github.com/trademaster7777/smb-ai-receptionist-kit
> Build an AI receptionist for my HVAC business.

**Agent**

> I'll use the SMB AI Receptionist skill in that repo. I've read `SKILL.md` and the templates. To tailor the kit, a few quick questions (short answers are fine, or say "use defaults"):
>
> 1. **Business basics**: What's the business name, and which towns or ZIP codes do you serve?
> 2. **Hours**: What are your hours, and what should happen after hours?
> 3. **Services and pricing**: What are your main services? Can I quote prices, give ranges, or say the team will confirm?
> 4. **Emergencies**: What counts as an emergency, and how should it be handled?
> 5. **Booking**: How do customers book today, and what details do you need?
> 6. **Must-ask / never-say**: Anything I must always ask, or must never promise?

**You**

> Maple Street Heating & Air. We cover Springfield and the towns around it, about a 25-mile radius. Mon–Fri 8–5, Saturday 9–1. After hours, take a message unless it's an emergency. We do repairs, installs and maintenance plans. Don't quote prices, say the tech confirms on site. No heat when it's freezing, or no AC in extreme heat for elderly customers, is an emergency: send it to our on-call tech. We book by phone callback. Never promise an arrival time.

**Agent**

> Got it. I assumed two defaults, both easy to change:
> - The assistant says it's an AI assistant if a caller asks.
> - Leads go to your email as a summary plus the JSON record.
>
> I've created `receptionist-maple-street-heating-air/`:
>
> | File | What's in it |
> | --- | --- |
> | `receptionist-prompt.md` | System prompt for Maple Street Heating & Air: greeting, hours, service-area check, no-price policy, emergency rules for no heat and no AC for elderly customers, on-call transfer, no arrival-time promises |
> | `lead-schema.json` | Core lead fields plus `custom_fields.system_type` (furnace, AC, heat pump) and `custom_fields.has_vulnerable_occupant` |
> | `missed-call-sms.md` | 3-message follow-up signed "Maple Street Heating & Air", with opt-out language |
> | `qa-test-scenarios.md` | 10 test calls rewritten for HVAC, including a no-heat winter night and a gas-smell call that goes to 911 |
>
> Here's the emergency section of your prompt:
>
> > **Business emergencies:** no heat when outdoor temperatures are near or below freezing; no air conditioning in extreme heat when an elderly or medically vulnerable person is in the home.
> > Collect the caller's name, callback number and address, then transfer to the on-call technician. If the transfer fails, mark the lead `emergency` and tell the caller the on-call team will call back.
> > **Gas smell, smoke or fire:** "That sounds like an emergency. Please hang up and call 911 right away."
>
> **Test these 3 first:**
> 1. Scenario 2: after-hours no-heat call, to confirm the on-call transfer works.
> 2. Scenario 3: gas smell, to confirm the caller is directed to 911.
> 3. Scenario 4: price shopper, to confirm no prices are quoted.
>
> Run all 10 QA calls from a test number before sending real customer calls to the receptionist, and have someone review the first week of transcripts.

---

## What to do next

- Paste `receptionist-prompt.md` into your voice-agent platform.
- Connect the lead record to wherever your team tracks leads (CRM, inbox or spreadsheet).
- Run `qa-test-scenarios.md` and fill in the test log.

# Missed-Call SMS Follow-Up Sequence

When a call is missed or drops before details are captured, a short text often brings the caller back. Send these only to callers who can legally be texted, and check the texting and consent rules in your region before turning automation on.

Replace `{{PLACEHOLDERS}}`. Keep each message short, friendly and free of links unless you use your own domain.

---

## Message 1: Right after the missed call (within 1–2 minutes)

> Hi, this is {{BUSINESS_NAME}}. Sorry we missed your call! How can we help? Reply here and we'll get right back to you. Reply STOP to opt out.

*Why:* It reaches the caller while they still need help, before they call a competitor.

## Message 2: If there's no reply after about 1 hour (during business hours)

> Hi again from {{BUSINESS_NAME}}. We'd still love to help with {{SERVICE_HINT}}. You can reply here with a good time to call, or call us back at {{PUBLIC_BUSINESS_NUMBER}}.

*Why:* A gentle nudge with an easy next step. Send it only during business hours.
*Tip:* Replace `{{SERVICE_HINT}}` with something general like "your project" if you don't know what they need.

## Message 3: Next business day, final follow-up

> Last note from {{BUSINESS_NAME}}: if you still need help, just reply to this text and we'll take care of you. Thanks!

*Why:* It closes the loop politely without nagging. Stop after this message.

---

## Rules

- **Stop immediately** if the caller replies, calls back, or sends STOP or any opt-out.
- Don't send more than 3 messages per missed call.
- Don't text numbers flagged as spam or robocalls.
- Don't include prices, promises or appointment times.
- Log every reply as a lead, using `lead-schema.json`, with `outcome: "callback_requested"`.

## After-hours variant of Message 1

> Hi, this is {{BUSINESS_NAME}}. Sorry we missed you, we're closed right now. Reply with what you need and we'll get back to you {{NEXT_OPEN_TIME}}. Reply STOP to opt out.

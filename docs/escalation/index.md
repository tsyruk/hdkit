# Escalation Guidelines

Escalating is not failing. Escalating with a bad handoff is.

## When to escalate

Escalate when any of these is true:

- [ ] The issue is **outside your permissions** or scope
- [ ] You have followed the documented steps and **it is still broken**
- [ ] **Multiple users or a whole site** are affected
- [ ] There is a **security concern** (phishing, malware, suspected breach, lost device)
- [ ] The **SLA is about to be breached**
- [ ] It involves **critical business systems** (finance, payroll, servers)
- [ ] You are **stuck for longer than your team's time limit** (ask what it is)
- [ ] The fix needs a **risky change** you are not approved to make

!!! danger "Security incidents"
    Phishing clicked, malware, lost device, or suspected account compromise: escalate immediately and follow the security process. Do not investigate alone or delete evidence.

## Priority guide

| Priority | Example | Typical approach |
|----------|---------|------------------|
| Critical | Outage, security incident, many users down | Escalate and notify immediately |
| High | One user fully blocked, deadline | Work quickly, escalate if no progress soon |
| Medium | Degraded but workable | Normal queue |
| Low | Request, cosmetic issue | Scheduled |

Use your company's actual definitions once you learn them.

## What to include in the handoff

- **Who:** user name, department, contact method, urgency
- **What:** exact symptoms and error messages, screenshots
- **Where:** device name, OS, application, location, network
- **When:** start time, frequency, last time it worked
- **Scope:** one user or many
- **What changed** recently
- **What you tried** and the result of each step
- **Current state** and business impact
- **Next step you recommend**, if you have one

## Handoff template

```
ESCALATION: [short title]
Priority: [level]   Escalating to: [team]

User: [name, dept, contact]
Device: [name, OS]
Issue: [one-sentence summary]
Started: [when]   Scope: [one / many]
Error: [exact text]

Steps taken:
1. ...
2. ...

Result: [still failing, how]
Business impact: [what they cannot do]
Recommended next step: [if any]
User has been told: [expectation set]
```

## After you escalate

- Tell the user what is happening and when they will hear back
- Stay on the ticket and follow up
- Ask what the fix was, and add it to this toolkit

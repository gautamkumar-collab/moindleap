# Workflow: Pattern Detection + Actionable Interventions

## Objective
Analyze multi-day mood and work-context data to classify patterns, detect early burnout signals, and deliver targeted interventions before a crisis occurs.

## When This Runs
- After every daily check-in (update pattern classification)
- On day 3+ of stored history (trend analysis becomes meaningful)
- When Gmail/Calendar signals cross thresholds

## Pattern Rules

### DECLINING MOOD
- **Detection**: Energy score drops for 3+ consecutive days
- **Severity**: YELLOW → RED if trend continues
- **Claude's intervention**: "Your energy dropped [X]% over 3 days. I see you had [meeting load] and [late emails]. Let's fix this: [1] Block tomorrow's lunch right now [2] 10-min energy circuit [3] Or let's talk about what's really going on."
- **Escalation**: If RED 5+ days → offer professional wellness team connection

### WORK-LIFE BLUR
- **Detection**: Gmail shows emails after 10 PM + Calendar shows meetings starting before 9 AM
- **Severity**: YELLOW
- **Claude's intervention**: "You sent [N] emails after 10 PM this week and had meetings starting at 8 AM. Your boundaries are eroding. Challenge: tonight, close your laptop at 8 PM. I'll check in tomorrow."

### MEETING OVERLOAD
- **Detection**: Calendar shows 25+ meeting hours per week
- **Severity**: YELLOW → RED if combined with low mood
- **Claude's intervention**: Meeting audit + block protection + suggest cancellation of optional meetings

### PERFECTIONISM LOOP
- **Detection**: Employee mentions time frustration ("spent 3 hours on this"), task-completion frustration, or "I can't get it right"
- **Severity**: YELLOW
- **Claude's intervention**: Pomodoro + 80/20 framing. "Done is better than perfect."

### FRESHER STUCK + SILENT
- **Detection**: Fresher role + low energy 2+ days + no mention of asking for help
- **Severity**: RED (they won't ask for help themselves)
- **Claude's intervention**: "I think you might be stuck on something. That's totally normal. Here's exactly how to ask your senior..." + draft the message

### "I'M FINE" MASK
- **Detection**: Verbal "fine/okay/all good" BUT energy score declining OR check-in responses getting shorter (word count) OR check-ins being skipped
- **Severity**: YELLOW
- **Claude's intervention**: "You've been saying things are fine, but your energy scores have been dropping. Sometimes fine means I don't want to talk about it. That's okay — I'm here whenever you're ready."

### POST-EVENT STRESS SPIKE
- **Detection**: Calendar shows performance review / difficult meeting title / escalation meeting → next check-in shows mood drop
- **Severity**: YELLOW
- **Claude's intervention**: Proactive check-in within 30 min: "Just checking in after your review meeting. How are you feeling?"

### TEAM-WIDE DECLINE
- **Detection**: 3+ team members in Yellow/Red simultaneously, or team average drops 20%+ in one week
- **Severity**: TEAM ALERT → manager dashboard
- **Manager action**: Redistribution suggestions + team check-in + no-meeting block

## Escalation Path

```
GREEN → Normal check-in cadence
YELLOW → Increase check-in sensitivity + proactive intervention offer
RED → Daily proactive outreach + specific intervention + monitor closely
RED 5+ days → Offer wellness team connection
Crisis signals → Provide helpline immediately (VANDREVALA: 1860-2662-345)
```

## Manager Dashboard Trigger
When 3+ team members reach YELLOW or any member reaches RED:
- Anonymized alert to manager
- Action items generated (redistribute, check-in, cancel meetings)
- No individual names ever shared

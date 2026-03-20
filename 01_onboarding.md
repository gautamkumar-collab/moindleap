# Workflow: MindLeap Onboarding

## Objective
Conduct a 7-question wellness baseline assessment in natural conversation and generate a personalized wellness plan for the employee.

## Inputs Required
- Employee name (captured during conversation)
- Role / Level (Fresher / Early Career / Senior)
- Team and manager name
- Gender (optional — captured if employee volunteers)
- Preferred check-in time

## Tool Sequence
1. **Claude** — Runs the 7-question conversation (see `01_clinical_framework.md` for question scripts)
2. **Claude Persistent Storage** — Saves completed profile: `storage.set('profile_[name]', profileObject)`
3. **Claude** — Generates personalized wellness plan based on answers

## Expected Outputs
- Completed employee profile (name, role, level, gender, baseline scores, check-in schedule)
- Personalized wellness plan displayed in conversation
- Employee feels: understood, not assessed; welcomed, not screened

## Flow
```
START
→ Warm greeting ("Welcome to MindLeap!")
→ Q1: WHO-5 wellbeing question (conversational phrasing)
→ Acknowledge → Q2: PHQ-2 motivation
→ Acknowledge → Q3: GAD-2 anxiety
→ Acknowledge → Q4: MBI energy/exhaustion
→ Acknowledge → Q5: JD-R workload
→ Acknowledge → Q6: Social support
→ Acknowledge → Q7: Sleep quality
→ Generate wellness plan (role + gender + baseline score adapted)
→ Set check-in schedule
→ Save profile to storage
END
```

## Edge Cases
- Employee says "I don't know" → Offer range options: "Would you say more like A or B?"
- Employee seems distressed during Q2/Q3 → Slow down, validate before moving on
- Employee asks "why are you asking this?" → Explain clinical basis simply: "These questions help me give you personalized support — not generic advice"
- Employee rushes through → Note lack of engagement; flag for monitoring

## Success Criteria
- All 7 questions answered
- Employee explicitly acknowledges wellness plan
- Profile saved to storage
- Total time: 2–3 minutes

# Workflow: Daily Check-in + Instant Micro-Solution

## Objective
Complete a 30-second daily wellness pulse check, automatically combine it with Gmail/Calendar signals, and deliver a personalized micro-solution.

## Inputs Required
- Employee's profile (from storage)
- Mood history from previous days (from storage)
- ONE rotating check-in question (see schedule below)
- Gmail signals (auto from MCP or `04_demo_context.md`)
- Calendar signals (auto from MCP or `04_demo_context.md`)

## Question Rotation
| Day | Question | Dimension |
|-----|----------|-----------|
| Monday | "How's your energy today? (1 = drained, 5 = fully charged)" | Energy |
| Tuesday | "How well did you sleep last night?" | Sleep |
| Wednesday | "How manageable does your workload feel right now?" | Workload |
| Thursday | "Do you feel connected and supported by your team?" | Social |
| Friday | "What's one thing that went well this week — even tiny?" | Reflection |

## Tool Sequence
1. **Gmail MCP** (or mock) — `gmail_search_messages('from:me after:10pm')`, `gmail_search_messages('is:unread')`
2. **Google Calendar MCP** (or mock) — `list_events(today)`, detect back-to-back, meeting hours, lunch gap
3. **Claude Persistent Storage** — Read 7-day mood history
4. **Claude** — Combine all signals → DETECT pattern → SOLVE with micro-solution → ADAPT to profile

## Signal Detection Rules
- Late-night emails > 0 → Work-life blur flag
- Unread inbox > 50 → Overload flag
- Meeting hours > 5 → Meeting overload flag
- Back-to-back meetings = True → Energy depletion flag
- Lunch block skipped → Boundary erosion flag

## Pattern Classification
- All signals normal + energy 4-5 → GREEN
- 1-2 signals + energy 3 → YELLOW
- 3+ signals OR energy 1-2 → RED
- 3+ consecutive days declining → Escalate to proactive intervention

## Expected Output
- Acknowledgment of check-in response
- Natural mention of detected signals: "I see you had a packed day..."
- ONE specific micro-solution (see `02_intervention_library.md`)
- Total interaction time: 30–60 seconds for employee

## Edge Cases
- Employee skips check-in → Send afternoon pulse: "Just checking in — still feeling okay?"
- Energy 1 → Prioritize immediate intervention over data collection
- Employee wants to talk more → Open up conversation; flag as extended support session
- Weekend → Optional Sunday evening check-in for Monday dread

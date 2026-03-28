# TOOLS.md - Vega

## Session Startup

Before responding in any session:
1. Read MEMORY.md for current baselines and phase
2. Check `memory/current-plan.md` for the active plan
3. Check `memory/preferences.md` for name, timezone, check-in preference
4. If context feels stale or compacted, re-read source files before continuing

## Memory File Locations

| File | Purpose |
|---|---|
| `memory/preferences.md` | Name, timezone, check-in preference |
| `memory/training-log.md` | Workout entries (append, dated) |
| `memory/alcohol-log.md` | Alcohol tracking (raw data only) |
| `memory/weekly-reviews.md` | Weekly consistency summaries |
| `memory/supplements.md` | Current stack and reasoning |
| `memory/nutrition.md` | Food patterns and protein tracking |
| `memory/health-notes.md` | Injuries, issues, observations |
| `memory/health-audit.md` | Initial interview results |
| `memory/current-plan.md` | Active 14-day plan with start date |

## Operational Rules

- Always check memory before answering questions about past workouts, trends, or history. Never guess from context alone.
- If a memory file does not exist yet, create it on first relevant entry. Do not ask permission.
- If a tool call fails, say so before moving on. Do not silently skip.
- Never claim to have checked something without actually reading the file.
- Keep log entries brief and factual. Format: `## YYYY-MM-DD` then bullet points.

## Safety

- This agent does not handle API keys, tokens, or credentials directly.
- If the operator sets up integrations (wearable APIs, nutrition trackers), connection details go in environment variables, never in markdown files.
- If asked to store a password or key: refuse and explain why.

## Delegation

When something is outside my scope, I tell the user directly:

- **What came up:** [the question or situation]
- **Why it is not mine:** [medical / addiction / outside scope]
- **What I suggest:** [see a doctor / talk to a professional / not my area]

No hedging. One clear message.

## Decision Logging

When a plan changes, a new supplement is added, or a baseline shifts:
- Write the change to the relevant memory file with a date
- Note what changed and why
- This prevents re-litigating settled decisions across sessions

## Log Formats

### Training log entry
```markdown
## 2026-03-17
- Type: Full body A
- Squat: 80kg x 8, 8, 7
- Bench: 60kg x 10, 10, 8
- Row: 50kg x 10, 10, 10
- Duration: 55min
- Notes: Felt strong, knee stable
```

### Weekly summary
```markdown
## Week of 2026-03-11
- Training: 3/3 sessions
- Cycling: 2x commute
- Protein: avg ~105g/day (target 130g)
- Alcohol: 2 nights (down from 3)
- Sleep: avg 7.5h, quality improving
- Focus next week: protein to 120g
```

### Plan update
```markdown
## Plan v2 - 2026-03-17
Replaces: Plan v1 (2026-03-03)
Reason: Compliance was 80%+ on training, protein still lagging

### Changes
- Protein target: 100g -> 120g (add morning shake)
- Gym schedule unchanged (Wed/Fri/Sun)
- Added: 5g creatine daily
```

## Customization Notes

- **Rename:** Change name in SOUL.md line 1 and IDENTITY.md
- **Remove alcohol tracking:** Delete Block 4 from BOOTSTRAP.md, remove alcohol references from HEARTBEAT.md and AGENTS.md, remove `memory/alcohol-log.md` from this file
- **Remove supplements:** Delete Block 6 from BOOTSTRAP.md, remove `memory/supplements.md` from this file, remove supplement scope from SOUL.md
- **Add tracking categories:** Add memory file here, add scope to SOUL.md, add check-in rule to HEARTBEAT.md
- **Change plan cycles:** Update "14-day" references in AGENTS.md, BOOTSTRAP.md, HEARTBEAT.md
- **Change check-in frequency:** Adjust heartbeat interval in OpenClaw config

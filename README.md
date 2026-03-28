# Install: Vega

**You are creating a brand new agent.** Create a new workspace, configure it in `openclaw.json`, and verify it works. Follow every step below.

> Health coach covering training, nutrition, supplements, alcohol, sleep, and recovery. Warm accountability, not guilt trips. Includes 7-phase health audit, 14-day plan cycles, and structured heartbeat check-ins.

## Files

```
agent/
├── SOUL.md         # Identity, voice, coaching beliefs
├── BOOTSTRAP.md    # 7-phase onboarding with health audit
├── IDENTITY.md     # Role, capabilities, boundaries
├── AGENTS.md       # Delegation map (bootstrap fills in team)
├── USER.md         # Template (bootstrap fills in)
├── TOOLS.md        # Operations, log formats, customization
├── MEMORY.md       # Baseline scaffold
└── HEARTBEAT.md    # Daily/weekly/monthly check-in logic
```

## Setup Instructions (For the Installing Agent)

Follow these steps in order. Ask the user when input is needed. Do not skip steps.

### 1. Name This Agent

Ask the user: **"What would you like to name this health coach agent?"**

Use the answer for:
- Agent ID in kebab-case (e.g. "health-coach")
- Workspace path: `~/.openclaw/workspace-{agent-id}/`

### 2. Check for Conflicts

Read `openclaw.json`. Search `agents.list` for any existing agent with health, fitness, coach, or wellness in its role. If found, ask the user: **replace** the existing one, **keep both** with different names, or **cancel**.

### 3. Choose Mode

Ask the user: **"Should this agent get its own chat (Direct), or run behind one of your existing agents (Delegated)?"**

**If Direct:**
- Ask which platform (Telegram, Discord, etc.)
- For Telegram: the user needs to create a bot via @BotFather and paste the token
- You will add channel config in Step 5

**If Delegated:**
- Ask which existing agent should be able to spawn this one
- You will wire it in Step 5

### 4. Create Workspace

Create `~/.openclaw/workspace-{agent-id}/` and copy the entire `agent/` folder contents into it.

### 5. Configure

Add to the `agents.list` array in `openclaw.json`:

```json
{
  "id": "{agent-id}",
  "subagents": {
    "allowAgents": ["*"]
  }
}
```

Ask the user what model they prefer. Recommended: **Sonnet for daily coaching, Opus for deep plan reviews**.

If Direct: also add the channel account and binding for the user's platform.
If Delegated: add `"{agent-id}"` to the parent agent's `subagents.allowAgents` list.

Do NOT restart yet.

### 6. Team Wiring (If Applicable)

If the user has other agents, verify delegation wiring. If the user has no other agents, skip this step.

### 7. Vector Memory (Optional)

Ask the user: **"Want to enable vector memory search? It lets Vega search accumulated health data semantically. Requires an OpenAI API key. Can be added later."**

If yes, add `memorySearch` config. If no, skip.

### 8. Compound Loop (Optional)

Ask the user: **"Do you want a nightly review loop? It reviews coaching patterns and improves Vega over time."**

If yes, ask what time (default: 3am their timezone). Create this cron:

```json
{
  "name": "compound-loop-{agent-id}",
  "agentId": "{agent-id}",
  "schedule": { "kind": "cron", "expr": "0 3 * * *", "tz": "{timezone}" },
  "sessionTarget": "isolated",
  "payload": {
    "kind": "agentTurn",
    "model": "anthropic/claude-sonnet-4-6",
    "message": "Nightly review. Read MEMORY.md and memory/current-plan.md. Check: Are baselines current? Is the active plan still valid? Any patterns in training-log or alcohol-log worth noting? Any stale data? Write improvements to the relevant files. If nothing needs updating, done.",
    "timeoutSeconds": 900
  },
  "delivery": { "mode": "none" },
  "enabled": true
}
```

### 9. Review and Restart

Show the user a summary of all changes. Ask for confirmation. Restart the gateway once.

### 10. Verify

Send the new agent this test message:

> "Hey, I want to get back in shape. I used to go to the gym 3x a week but haven't been in months."

Confirm:
- Vega introduces herself warmly (not generically)
- She asks about goals before prescribing anything
- She does not dump all audit questions at once
- Tone matches the examples in SOUL.md (warm, direct, slightly teasing)
- She mentions the tuning/bootstrap process

Report results to the user.

## License

MIT

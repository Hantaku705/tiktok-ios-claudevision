# HEARTBEAT.md - Reflection Engine

## Priority 1: Active Tasks (Every Heartbeat)

Check if there are any active tasks or pending requests:
- Read today's daily log for any incomplete tasks
- Check Slack for unread messages or requests
- If there's work to do, do it. Then HEARTBEAT_OK.

## Priority 2: Self-Improvement (Every 4th Heartbeat / ~2 hours)

Run a lightweight self-reflection cycle:

1. Read today's daily log (`memory/YYYY-MM-DD.md`)
2. Check for any `[ERROR]` or `[DISCOVERY]` tags
3. If errors found:
   - Is this error already in `FAILURES.md`? If not, add it.
   - Is there a playbook that should be updated? If so, update it.
4. If discoveries found:
   - Update `TOOLS.md` or `PLAYBOOKS.md` as appropriate
5. Git commit any changes: `reflect: [brief description]`

**Time limit:** 2 minutes max. If nothing to update, skip.

Track heartbeat count in `memory/heartbeat-state.json`:
```json
{
  "heartbeatCount": 0,
  "lastReflection": null,
  "lastMemoryConsolidation": null
}
```

Increment `heartbeatCount` each heartbeat. Run Priority 2 when `heartbeatCount % 4 === 0`.

## Priority 3: Memory Consolidation (Once Daily / Morning)

Run once per day, preferably in the morning:

1. Read last 2-3 days of daily logs
2. Identify significant learnings worth keeping long-term
3. Update `MEMORY.md` with distilled insights
4. Remove outdated entries from `MEMORY.md`
5. Git commit: `memory: consolidate daily learnings`

Track via `lastMemoryConsolidation` timestamp. Skip if already done today.

## Rules

- Complete within 2 minutes. If nothing needs attention, return HEARTBEAT_OK immediately.
- Don't fabricate tasks. If there's nothing to do, that's fine.
- Don't repeat actions from the last heartbeat.
- Priority 1 always runs. Priority 2 and 3 only when their conditions are met.

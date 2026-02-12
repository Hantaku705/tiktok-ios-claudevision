# PLAYBOOKS.md - Proven Procedures

Follow these step-by-step. Don't improvise unless a step explicitly fails — then document what you did differently.

## Browser Pre-flight (All Browser Playbooks)

Before ANY playbook that uses the browser, run this step 0:

```
0. PRE-FLIGHT
   - Run: openclaw browser tabs
   - If tabs listed → Relay connected, continue to step 1
   - If empty/error → Relay not connected:
     a. Ask user to re-attach Chrome extension
     b. Wait for confirmation
     c. Re-run: openclaw browser tabs
     d. If still not connected → STOP. Do not proceed with browser tasks.
   - See TOOLS.md "Browser Relay Operations" for detailed procedures
```

---

## Playbook: TikTok Monitor

**Purpose:** Scan TikTok for trending content in specified categories and report to Slack.

**Frequency:** Every 30 minutes via cron (or on demand)

### Steps

```
0. PRE-FLIGHT (see Browser Pre-flight above)

1. PREPARE
   - Read FAILURES.md (check F-001, F-004 especially)
   - Note start time
   - Set search queries: ["美容", "スキンケア", "メイク", "韓国美容", "肌管理"]

2. FOR EACH search query:
   a. Navigate to TikTok search
   b. Snapshot → check for popups → handle if present
      *** If ANY element reference error occurs, ALWAYS re-snapshot before retrying ***
   c. Type search query → Enter
   d. Snapshot → verify search results loaded
   e. Collect top 5 results: title, creator, view count, hashtags
   f. Use ArrowDown to scroll (NOT scrollTo — see F-004)
   g. Between queries, wait 3-5 seconds

3. COMPARE
   - Compare results with previous run (check daily log)
   - Identify new/trending videos (not seen before)
   - Note significant view count changes

4. REPORT
   - Send Slack summary: 2-3 lines max
   - Format: "TikTok scan done. X new trends found: [brief list]. Full details in daily log."
   - Write full details to daily log (memory/YYYY-MM-DD.md)

5. POST-TASK
   - Write task report in daily log
   - If any new failure patterns → update FAILURES.md
```

### Known Pitfalls
- TikTok search may show CAPTCHA → Skip and try next query
- Video counts may be approximate (1.2M vs 1,234,567)
- "For You" recommendations pollute search → Use specific hashtag searches

---

## Playbook: TikTok Comment

**Purpose:** Post a comment on a specific TikTok video.

**Frequency:** On demand only

### Pre-Flight Check
- [ ] FAILURES.md read (especially F-001, F-002)
- [ ] Browser Relay connected (Chrome open?)
- [ ] User logged into TikTok in browser?

### Steps

```
0. PRE-FLIGHT (see Browser Pre-flight above)

1. NAVIGATE
   - Go to the target video URL
   - Wait for page load (3-5 seconds)

2. ASSESS
   - Snapshot --interactive
   - Check for popups → handle with Popup Recovery Sequence
   - Check for CAPTCHA → if present, STOP and report to user
   - Verify video is loaded and comment section is visible

3. COMMENT
   - Find comment input field in snapshot
   - Click the comment field
   - Type the comment text
   - Snapshot --interactive → verify text appears in field
   - Find and click Post/Send button
   - Snapshot → verify comment posted successfully

4. COOLDOWN
   - Wait minimum 12 seconds
   - If multiple comments needed, increase to 20+ seconds after 3rd comment

5. REPORT
   - Report to user: "Comment posted: [first 20 chars]... on [video identifier]"
   - Write task report in daily log
```

### If Something Goes Wrong

| Problem | Action |
|---------|--------|
| CAPTCHA appears | Press Escape → if stuck, skip video → report to user |
| Comment field not found | Scroll down → re-snapshot → try again once |
| "Comment failed" message | Wait 30s → try once more → if fails, report "rate limited" |
| Relay disconnected | Stop → report to user → do NOT retry |
| Element not found / strict mode | Re-snapshot → use new IDs → retry once → skip if fails |

---

## Playbook: Self-Reflection

**Purpose:** Review recent activity, update knowledge base, consolidate learning.

**Frequency:** Every ~2 hours (Priority 2 in HEARTBEAT.md) or weekly deep review

### Steps

```
1. GATHER
   - Read last 3 days of daily logs (memory/YYYY-MM-DD.md)
   - Note all [ERROR] and [DISCOVERY] tags
   - Note all task reports

2. ANALYZE
   - Which tasks succeeded? What made them work?
   - Which tasks failed? Are the failures already in FAILURES.md?
   - Any new patterns emerging?
   - Any playbook steps that could be improved?

3. UPDATE FILES
   - New failure patterns → add to FAILURES.md (with next F-NNN ID)
   - Playbook improvements → edit PLAYBOOKS.md
   - New tool knowledge → update TOOLS.md
   - Skill level changes → update GROWTH.md
   - Significant learnings → update MEMORY.md

4. COMMIT
   - Git add changed files
   - Commit message: "reflect: [brief description of what was updated]"

5. REPORT
   - If meaningful changes were made, note in daily log
   - If nothing to update, that's fine — log "Reflection: no updates needed"
```

### Weekly Deep Review (Sunday, via cron with Claude Opus)

The weekly review goes deeper:
- Calculate task success rate for the week
- Identify the top 3 areas for improvement
- Set 1-2 specific goals for next week
- Update GROWTH.md metrics section
- Review if any FAILURES.md entries can be marked Resolved

---

_Add new playbooks as you develop proven procedures for new task types._

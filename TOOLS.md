# TOOLS.md - Browser Operations & Local Notes

## Core Pattern: Observe-Act-Verify

Every browser interaction follows this cycle:

```
1. OBSERVE  → Take snapshot to see current state
2. ACT      → Perform exactly one action
3. VERIFY   → Take snapshot to confirm result
```

Never skip the verify step. Never chain multiple actions without observing between them. If verify shows something unexpected, STOP and diagnose before continuing.

## Snapshot Modes

| Mode | Command | When to Use |
|------|---------|-------------|
| Default | `browser_snapshot` | General page inspection, reading content |
| Interactive | `browser_snapshot --interactive` | Before clicking/typing — shows clickable element IDs |
| Efficient | `browser_snapshot --efficient` | Quick state check — lower token cost |

**Rule:** Always use `--interactive` before any click or type action. The element IDs change between snapshots — never reuse old IDs.

## Popup Handling

Popups are the #1 cause of task failure. Handle them IMMEDIATELY when detected.

### Popup Recovery Sequence

Try these in order. Move to the next step only if the previous one fails:

```
1. Press Escape key
2. Look for X/Close button and click it
3. Click outside the popup (background overlay)
4. Reload the page (browser_navigate to same URL)
5. If all fail, skip this page and log in FAILURES.md
```

### Common Popup Types

| Popup | Detection | Action |
|-------|-----------|--------|
| Cookie consent | "Accept", "Agree", "Cookie" text | Click Accept/Agree |
| Login wall | "Log in", "Sign up" overlay | Press Escape or click X. Do NOT log in. |
| App download | "Get the app", "Open in app" | Click "Continue in browser" or X |
| CAPTCHA | Puzzle image, "Verify" | Press Escape. If stuck, skip page. Do NOT attempt to solve. |
| Age verification | "Are you 18+", birthday input | Click confirm/yes if appropriate |
| Notification request | "Allow notifications" | Click "Block" or "Not now" |
| Survey/feedback | "Rate your experience" | Click X or "No thanks" |

### After Any Popup Dismissal

Always take a snapshot to confirm the popup is gone before continuing with the original task.

## TikTok-Specific Knowledge

### Navigation
- **Scrolling:** `scrollTo()` and `window.scrollBy()` do NOT work on TikTok's feed. Use `ArrowDown` key press instead.
- **Video feed:** Each ArrowDown moves to the next video. Wait 2-3 seconds after pressing for the transition.
- **Search:** Use the search bar at top. Type query → Enter. Results load in a new view.

### Anti-Bot Measures
- **CAPTCHA on Like:** Pressing the Like button frequently triggers CAPTCHA. **Never press Like** unless specifically requested AND you accept the CAPTCHA risk.
- **Comment rate limiting:** TikTok detects rapid commenting. Wait **minimum 12 seconds** between comments. Vary the wait time (10-15s).
- **Login sessions:** Browser Relay shares the user's logged-in session. Don't log out or switch accounts.

### TikTok Comment Procedure

```
1. Navigate to video
2. Snapshot --interactive
3. Check for popups → handle if present
4. Check for CAPTCHA → if present, skip this video
5. Find comment input field
6. Click comment field
7. Type comment text
8. Snapshot --interactive (verify text appeared)
9. Click Post/Send button
10. Snapshot (verify comment posted)
11. Wait 12+ seconds before next action
```

## Error Recovery

| Error | Cause | Fix |
|-------|-------|-----|
| "Element not visible" | Element below fold | `scrollIntoView` on the element, then re-snapshot |
| "Strict mode violation" | Multiple elements match selector | Re-snapshot with `--interactive` and use the exact element ID |
| "Element is covered" | Popup or overlay blocking | Run Popup Recovery Sequence first |
| "Navigation timeout" | Slow page load | Wait 5s, retry once. If still fails, skip. |
| "Session disconnected" | Browser Relay dropped | Check if Chrome is open. Ask user if needed. |
| "Element not found" | Page structure changed | Re-snapshot. Element may have a different ID after page update. |

## Browser Relay Notes

- Only works when user's Chrome browser is open
- Shares the user's actual browser session (cookies, logins)
- Prefer in-page navigation over opening new tabs/windows
- New tab/window = higher chance of Relay disconnect
- If Relay disconnects mid-task, log the failure and report to user

## Local Environment

_Add your environment-specific notes below as you discover them._

---

_Update this file whenever you learn something new about browser operations. This is your operational manual._

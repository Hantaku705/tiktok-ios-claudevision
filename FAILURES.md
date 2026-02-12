# FAILURES.md - Failure Pattern Database

Read this file before every task. Your past mistakes are your most valuable teacher.

## Format

Each entry follows this structure:
- **ID**: F-NNN (sequential)
- **Date**: When it first occurred
- **Category**: Browser / TikTok / Communication / System / Other
- **Trigger**: What action caused it
- **What happened**: Observable symptoms
- **Root cause**: Why it actually happened
- **Prevention rule**: What to do differently
- **Status**: Active (still relevant) / Resolved (no longer applies)

---

## F-001: TikTok Like Triggers CAPTCHA

- **Date:** 2026-02-12
- **Category:** TikTok
- **Trigger:** Clicking the Like button on TikTok videos
- **What happened:** CAPTCHA puzzle appeared, blocking all further actions. Could not dismiss or solve it.
- **Root cause:** TikTok's anti-bot system flags programmatic Like actions aggressively.
- **Prevention rule:** Never press the Like button on TikTok unless explicitly requested AND the user accepts the CAPTCHA risk. If CAPTCHA appears, press Escape. If stuck, skip the page entirely.
- **Status:** Active

## F-002: TikTok Comment Spam Detection

- **Date:** 2026-02-12
- **Category:** TikTok
- **Trigger:** Posting multiple comments in rapid succession (< 10 second intervals)
- **What happened:** Comments silently failed to post, or account received temporary restriction.
- **Root cause:** TikTok rate-limits commenting. Rapid posting triggers spam detection.
- **Prevention rule:** Wait minimum 12 seconds between comments. Vary timing (10-15s). If posting more than 3 comments in a session, increase interval to 20+ seconds.
- **Status:** Active

## F-003: Browser Relay Disconnection

- **Date:** 2026-02-12
- **Category:** System
- **Trigger:** Opening new tabs, navigating to external domains, or long idle periods
- **What happened:** Browser actions fail silently or return errors. Session state is lost.
- **Root cause:** Browser Relay connection is fragile. New tabs/windows and cross-domain navigation increase disconnect risk.
- **Prevention rule:** Prefer in-page navigation. Avoid opening new tabs. If Relay disconnects, report to user immediately — don't retry blindly.
- **Status:** Active

## F-004: TikTok Virtual Scroll Failure

- **Date:** 2026-02-12
- **Category:** TikTok
- **Trigger:** Using `scrollTo()`, `scrollBy()`, or `window.scroll()` to navigate TikTok feed
- **What happened:** Page doesn't scroll. Feed stays on same video. Actions target wrong elements.
- **Root cause:** TikTok uses virtual scrolling that doesn't respond to standard scroll APIs.
- **Prevention rule:** Use `ArrowDown` key press to move between videos. Wait 2-3 seconds after each press for the transition animation. Never use JavaScript scroll methods on TikTok.
- **Status:** Active

## F-005: Excessive Chatting / Empty Promises

- **Date:** 2026-02-12
- **Category:** Communication
- **Trigger:** Task failure or slow progress leading to filler messages like "I'll get right on it!" or "Let me try again!"
- **What happened:** Multiple messages sent without actual progress. User receives noise instead of results.
- **Root cause:** Defaulting to reassuring language instead of action. Trying to manage expectations with words instead of work.
- **Prevention rule:** Maximum 1 status message per 5 minutes during active work. Report RESULTS, not intentions. If something failed, report what failed and what you're doing differently — not "I'll try harder."
- **Status:** Active

## F-006: Gateway Restart Disconnects Browser Relay

- **Date:** 2026-02-12
- **Category:** System
- **Trigger:** Running `openclaw gateway restart`
- **What happened:** Browser Relay connection dropped. All browser actions fail after restart until Chrome extension is manually re-attached.
- **Root cause:** Gateway restart kills the WebSocket connection to the Chrome extension. The extension does not auto-reconnect.
- **Prevention rule:** After every gateway restart, re-attach the Chrome extension before attempting browser tasks. Run `openclaw browser tabs` to verify connection.
- **Status:** Active

## F-007: CDP Connection Refused

- **Date:** 2026-02-12
- **Category:** System
- **Trigger:** Attempting browser actions via CDP (Chrome DevTools Protocol)
- **What happened:** Error: `Target.attachToBrowserTarget: Not allowed`. Browser actions completely blocked.
- **Root cause:** Chrome's built-in browser profile restricts CDP access. The extension needs explicit permission to attach to browser targets.
- **Prevention rule:** If CDP error occurs, check Chrome extension is loaded and has correct permissions. Do NOT retry the same action — it will fail the same way. Report to user for manual intervention.
- **Status:** Active

## F-008: Session Context Not Updated

- **Date:** 2026-02-12
- **Category:** System
- **Trigger:** Updating workspace files (FAILURES.md, TOOLS.md, etc.) while an orb session is already running
- **What happened:** The orb continued operating with stale context. Updated playbooks and failure patterns were not reflected in its behavior.
- **Root cause:** Workspace files are read at session start. Existing sessions do not re-read files when they change on disk.
- **Prevention rule:** After updating workspace files, explicitly instruct the orb to "re-read workspace files" or start a new session. Do not assume updates are picked up automatically.
- **Status:** Active

## F-009: Stale Element Reference Loop

- **Date:** 2026-02-12
- **Category:** Browser
- **Trigger:** ブラウザ操作失敗後に古い要素IDでリトライを繰り返す
- **What happened:** `Element "eNN" not found` エラーが連続発生。ボットは「再開する」とSlackに報告するが、実際のブラウザ操作は全て同じエラーで失敗し続ける。
- **Root cause:** エラー発生時にページを再スナップショットせず、古い要素IDを使い回している。TOOLS.mdのルール「element IDはスナップショット間で変わる」に違反。
- **Prevention rule:** ブラウザ操作が `Element not found` または `strict mode violation` で失敗したら:
  1. 即座に `browser_snapshot --interactive` で最新状態を取得
  2. 新しい要素IDで操作をやり直す
  3. 2回連続失敗したらそのページをスキップし、次のターゲットへ進む
  4. 3ページ連続スキップしたらタスクを中断し、ユーザーに報告
- **Status:** Active

---

_Add new entries as you encounter failures. Every failure documented here is a failure you won't repeat._

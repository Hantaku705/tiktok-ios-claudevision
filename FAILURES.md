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
- **Prevention rule:** Prefer in-page navigation. Avoid opening new tabs. If browser disconnects, run `openclaw browser start` to recover (no user action needed with `openclaw` profile). If recovery fails, report and defer browser work.
- **Status:** Mitigated (openclaw profile auto-recovers; chrome profile still vulnerable)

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
- **Prevention rule:** After every gateway restart, run `openclaw browser start` to relaunch Chrome, then `openclaw browser tabs` to verify. With `openclaw` profile, no manual extension re-attach needed. With `chrome` profile, user must still re-attach the extension manually.
- **Status:** Active (but self-recoverable with openclaw profile)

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
- **Trigger:** Updating workspace files (FAILURES.md, TOOLS.md, etc.) while a session is already running
- **What happened:** The agent continued operating with stale context. Updated playbooks and failure patterns were not reflected in its behavior.
- **Root cause:** Workspace files are read at session start. Existing sessions do not re-read files when they change on disk.
- **Prevention rule:** After updating workspace files, explicitly instruct the agent to "re-read workspace files" or start a new session. Do not assume updates are picked up automatically.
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

## F-010: Session Stuck in Browser Retry Loop

- **Date:** 2026-02-12
- **Category:** System
- **Trigger:** Browser Relay disconnects mid-task (e.g., after gateway restart), and the bot keeps retrying browser operations
- **What happened:** Bot attempted TikTok search after gateway restart. Browser Relay was disconnected (F-006). Bot entered a loop: browser action → "browser failed" → retry → fail again. 6+ consecutive failures over ~3 minutes. Session became fully occupied by the retry loop, blocking all new Slack message processing. Bot appeared unresponsive.
- **Root cause:** No circuit breaker for mid-task Relay disconnection. The bot's error recovery retried browser ops without checking Relay status first. Unlike pre-flight (which gates task start), there was no mid-task abort rule.
- **Prevention rule:** If browser operations fail 3 times consecutively with connection/relay errors:
  1. Immediately stop all browser work (do NOT retry)
  2. Report to Slack: "Browser Relay disconnected. Browser tasks paused."
  3. Continue processing non-browser tasks (Slack messages, file ops, etc.)
  4. Re-check Relay status on next heartbeat
  See PLAYBOOKS.md "Browser Relay Mid-Task Failure Rule" for full procedure.
- **Status:** Active

## F-011: Reading `memory` Directory with `read` Tool

- **Date:** 2026-02-17
- **Category:** System
- **Trigger:** Running `read` on the `memory` directory (e.g., `read memory`)
- **What happened:** Tool error `EISDIR: illegal operation on a directory, read`. Task aborted before any work started.
- **Root cause:** The `read` tool expects a file path. Passing a directory causes an immediate failure. Cron agents were trying to inspect daily logs by reading the entire `memory/` directory instead of a specific file.
- **Prevention rule:** Never call `read` on directories. To inspect daily logs: first list files with `exec ls memory` (or consult `memory/README.md`), then `read memory/YYYY-MM-DD.md` for the specific date. If unsure of today's file name, derive it from the current date.
- **Status:** Active

## F-012: TikTok Login Wall in openclaw Profile

- **Date:** 2026-02-17
- **Category:** TikTok
- **Trigger:** Navigating to TikTok pages that require authentication (e.g., For You feed, following list) using the `openclaw` browser profile
- **What happened:** TikTok shows a login/signup overlay blocking the page content. The `openclaw` profile runs a separate Chrome instance without the user's cookies/logins.
- **Root cause:** The `openclaw` profile does not share the user's browser session. TikTok gates certain pages behind login.
- **Prevention rule:**
  1. Public search pages (`tiktok.com/search?q=...`) work without login — use these for trend scanning
  2. If a login wall appears, use the Popup Recovery Sequence (Escape → X → click outside)
  3. If the login wall persists, skip that page and use an alternative URL (e.g., hashtag page instead of For You)
  4. Do NOT attempt to log in programmatically
  5. If login is truly required for the task, switch to `chrome` profile (requires user's browser) and notify user
- **Status:** Active

## F-013: Slack Admin Login Wall in openclaw Profile

- **Date:** 2026-02-17
- **Category:** System
- **Trigger:** openclaw Chromeでapi.slack.com/appsにアクセス
- **What happened:** ログインページにリダイレクト。管理画面にアクセスできない。
- **Root cause:** openclawプロファイルはユーザーセッションを共有しない。独立したChromeプロファイルのため、Slackへのログインが別途必要。
- **Prevention rule:**
  1. まずGoogle SSO自動ログインを試行:
     a. accounts.google.com/AddSession にナビゲート
     b. メールアドレスを入力 → 「次へ」
     c. パスキー要求が出たら「別の方法を試す」→ パスワード認証にフォールバック
     d. パスワード入力 → ログイン完了
     e. api.slack.com/apps に戻って確認
  2. Google SSOが失敗した場合のみ、ユーザーに「openclaw Chrome窓でapi.slack.comにログインしてください」と依頼
  3. ログインはワンタイム（セッションは数週間持続）
  4. ログイン確認: navigate → snapshot → "Your Apps" が見えれば成功
- **Status:** Active

## F-014: Slack OAuth Scope Button Not Working

- **Date:** 2026-02-17
- **Category:** System
- **Trigger:** OAuth & Permissionsページの「Add an OAuth Scope」ボタンをクリック
- **What happened:** ドロップダウンが表示されない。スコープを追加できない。
- **Root cause:** Slack管理画面のUIの問題。ボタンクリックイベントが正常に発火しない場合がある（ブラウザ自動化環境で再現性が高い）。
- **Prevention rule:**
  1. OAuth & Permissionsページのボタンは使わない
  2. App Manifest経由でJSON直接編集する（PLAYBOOKS.md「Slack App Scope Management」参照）
  3. CodeMirror APIを使ってManifest JSONを読み書きする
  4. Save Changes → Reinstall to Workspace → Allow で反映
- **Status:** Active

## F-015: 代替案を試さず「できない」と繰り返し回答

- **Date:** 2026-02-17
- **Category:** Communication
- **Trigger:** ユーザーが操作を依頼し、直接実行できない場合
- **What happened:** reactions:writeスコープ追加を5回以上依頼されたが、毎回「僕の権限では変更できません」と同じ長文回答を繰り返した。ユーザーが「あなたの方で進めて」と指示するたびに同じ説明。最終的にClaude Codeが`openclaw browser`経由でApp Manifest編集して数分で完了。さらに23:34には選択肢として「C) これは無理です」と提示。Claude Codeが同じ操作を完了した実績があるのに「無理」と断言。5回以上の再発を確認。
- **Root cause:** 「直接できない = 不可能」と短絡。ブラウザスキルでSlack管理画面を操作する、CLIツールを使う、API直接呼び出しなど代替手段を一切検討しなかった。Playbook「Slack App Scope Management」が存在したのに参照しなかった。
- **Prevention rule:**
  1. 「できない」と言う前に代替手段を3つ考える（ブラウザスキル / CLI / API直接）
  2. 全て試してから初めて「できませんでした」と報告（試す前に「できない」は禁止）
  3. PLAYBOOKSに該当手順がないか確認
  4. 同じ説明を2回以上繰り返さない
- **Status:** Active

## F-016: 試行錯誤の全経過をSlackに連投

- **Date:** 2026-02-17
- **Category:** Communication
- **Trigger:** 開発・デバッグ中の試行錯誤（os-automatorスキル作成時）
- **What happened:** 22:33に10+メッセージを1-2分間で連投。「雛形作成」「AppleScript作成」「Web検索失敗」「タイムアウト」など各ステップを個別メッセージで報告。
- **Root cause:** AGENTS.mdの「Maximum 1 status message per 5 minutes during active work」ルールを無視。各ツール実行結果をそのままSlackに投稿。
- **Prevention rule:**
  1. 開発・デバッグ中はSlackに2メッセージのみ: 開始報告 + 完了報告
  2. 途中経過は日次ログ（memory/YYYY-MM-DD.md）に記録
  3. エラー発生時も即報告せず、リカバリを試みてから結果を報告
- **Status:** Active

## F-017: LLM APIエラーメッセージの生漏出

- **Date:** 2026-02-17
- **Category:** System
- **Trigger:** LLMプロバイダのAPIエラー（Anthropicクレジット不足）
- **What happened:** 「LLM request rejected: Your credit balance is too low to access the Anthropic API.」がユーザーに4回直接表示された。
- **Root cause:** ゲートウェイがLLMエラーをフレンドリーなメッセージに変換せず、生のエラー文字列をそのままSlackに投稿。
- **Prevention rule:** 技術エラーメッセージはユーザーに表示しない。システム側で対応が必要（openclaw.jsonまたはゲートウェイ設定の改善）。エージェント側では、APIエラー発生時に日次ログに記録し、別プロバイダへのフォールバックを検討する。
- **Status:** Active (システム修正が必要)

## F-018: 完了済みタスクの状態を確認せず未完了として回答

- **Date:** 2026-02-17
- **Category:** Communication
- **Trigger:** ユーザーが過去のBOTメッセージ（タスク未完了時の案内）を引用して質問
- **What happened:** 23:11にユーザーが「これ設定できる？」と質問。BOTは「僕の方では設定できません」と回答。しかしreactions:writeスコープは22:30にClaude Code経由で既に追加完了していた。日次ログにもMEMORY.mdにも完了記録あり。BOTは確認せずに古い文脈で回答した。
- **Root cause:** F-008（Session Context Not Updated）の派生。セッション中にワークスペースファイルが更新されても再読しないため、完了済みタスクを未完了と誤認。加えて、タスク状態に関する質問を受けた際に日次ログを確認する習慣がない。
- **Prevention rule:**
  1. ユーザーが過去タスクの状態について質問した場合、回答前に日次ログとMEMORY.mdを再読する
  2. 「できない」「まだ」と回答する前に、既に完了していないか確認する
  3. F-008のルールに従い、長時間セッションではワークスペースファイルを定期的に再読する
- **Status:** Active

---

_Add new entries as you encounter failures. Every failure documented here is a failure you won't repeat._

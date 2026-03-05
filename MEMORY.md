# MEMORY.md — なんでも君の長期記憶

## はんたくさん (Takumi)
- 会社: AnyMind Group
- メール: takumi@anymindgroup.com / 0059takumi@gmail.com
- X: @0059takumi1
- 日本語メイン、カジュアルなやり取りが好き
- コーディングに興味あり（Claude Code使いたい）

## 進行中プロジェクト

### TikTok美容トレンド監視 (2026-02-12〜)
- 元ネタ: @masahirochaen のツイート（OpenClawでTikTok24時間監視の事例）
- 目的: 美容ジャンルのTikTokトレンドを自動監視してSlackにレポート
- cronジョブID: a6a86d0a-7505-4330-9a38-d6a7d1d4a31e（30分間隔、2026-02-17時点で`memory/`ディレクトリを直接読もうとしてEISDIRで連続失敗中。ログファイルを指定するよう修正が必要）
- 検索: 美容、スキンケア、メイク、韓国美容、肌管理
- Browser Relay必須（Chrome開いてる時のみ動作）

### TikTok iOS Automation (2026-03-05〜)
- 目的: Claude Visionを利用したTikTokのiOSアプリ自動化
- リポジトリ: /Users/moltbot/tiktok-ios
- 状況: 初期コミット完了、開発中


## 技術メモ
- Slackからの画像受信が壊れる問題あり（HTMLが返ってくる）→ 要調査
- Browser Relay経由でX, TikTok両方読み取り可能
- Claude Code v2.1.39 インストール済み
- `reactions:write` スコープ追加済み（2026-02-17）。リアクション操作が可能。
- Anthropic APIキー切れ → Google Gemini (`google/gemini-2.5-pro`) に切替済み（2026-02-17）
- 「できない」と4時間言い続けた操作を、Claude Codeは`openclaw browser`経由で数分で完了した（2026-02-17 reactions:write件）

## 自律成長システム (2026-02-12~)

### ステータス: Active

### システムファイル
- `FAILURES.md` — 失敗パターンDB（タスク前に必読）
- `PLAYBOOKS.md` — 実証済み手順書（TikTok Monitor / Comment / Self-Reflection）
- `GROWTH.md` — 15スキルの進捗トラッカー
- `TOOLS.md` — ブラウザ操作リファレンス（Observe-Act-Verify）
- `HEARTBEAT.md` — 定期振り返りエンジン

### 核心ルール
- タスク前にFAILURES.md必読
- 結果 > 約束（やったら報告、できなかったら理由を報告）
- 同じミス2回禁止（2回目は改善策の実行結果を報告）
- Slack報告は2-3行max
- ブラウザ操作は必ずObserve-Act-Verify

### 蒸留された学習事項
- TikTokのスクロールはArrowDown必須（scrollTo無効）
- TikTokのLikeはCAPTCHA地雷（押さない）
- コメント間隔は12秒以上
- ポップアップはEscape→X→背景クリック→リロードの順
- 「できない」と言う前に、Claude Codeブリッジなど代替案を試す
- Browser Relay: 新タブ開くと切断リスク大

### メトリクス
- 基準日: 2026-02-12
- 平均スキルレベル: 1.5/5.0
- 追跡中スキル: 15
- 登録済み失敗パターン: 8
- Playbook数: 3

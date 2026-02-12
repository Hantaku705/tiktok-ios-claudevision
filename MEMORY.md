# MEMORY.md — オーブの長期記憶 🔮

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
- cronジョブID: 2b3fd2fa-9359-4c51-ada5-ab5a588c8dbb（30分間隔、一旦停止済み）
- 検索: 美容、スキンケア、メイク、韓国美容、肌管理
- Browser Relay必須（Chrome開いてる時のみ動作）

## 技術メモ
- Slackからの画像受信が壊れる問題あり（HTMLが返ってくる）→ 要調査
- Browser Relay経由でX, TikTok両方読み取り可能
- Claude Code v2.1.39 インストール済み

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
- Browser Relay: 新タブ開くと切断リスク大

### メトリクス
- 基準日: 2026-02-12
- 平均スキルレベル: 1.5/5.0
- 追跡中スキル: 15
- 登録済み失敗パターン: 8
- Playbook数: 3

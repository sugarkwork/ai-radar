---
name: "Grok Bot Telegram Bridge"
genre: "agent-framework"
url: "https://github.com/Ashe-Oro/grokbot-telegram-bridge"
flags: ["unverified"]
risk_notes: "READMEは公開ボット向けの堅牢化が未完了と明記。メール・資金・業務にアクセスできるボットへの接続にはSECURITY.mdの確認を推奨している。安全性の実効性はREADMEだけでは確定できない。"
repo: "Ashe-Oro/grokbot-telegram-bridge"
stars: 0
forks: 0
open_issues: 6
size_kb: 247
language: "Python"
created: "2026-11-11"
updated: "2026-11-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135516231721451889"]
fetched_at: "2026-12-23T10:04:38.609909+00:00"
---

# Grok Bot Telegram Bridge

## 出来ること

- TelegramのDMやグループからGrok Botと会話するための橋渡し。READMEによると、承認済みユーザーを対象に写真・音声メモを扱い、グループではメンションまたは返信に応答する。管理者はGrok BotのWebhookに到達し、一般メンバーはツールなしのモデル呼び出しで応答を受ける設計。

## 目的・背景

- 作者は、Grok Botに組み込みのTelegramチャネルがないため、家族や小規模チームで共有できる接続を作ったと説明している。

## 依存関係

- 中継本体はPython標準ライブラリを使用。音声メモのローカル文字起こしには任意のfaster-whisperを利用する。READMEではデータベース不要とされる。

## 実行条件

- Grok Bot側の常時稼働Linuxコンピューターで実行する構成。中継はTelegramへのロングポーリングとWebhookへの送信を行う。READMEでは受信ポートやトンネルは不要と説明している。初期管理者はGROKBOT_ADMINSまたは承認コマンドで指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存のGrok BotにREADME記載のSETUP-PROMPT.mdの指示を渡し、専用の新しいGrok Botを作成する。新しいチャットでdocs/SETUP-GUIDE.mdに従い、BotFatherでのBot作成、受信Webhook作成、必要に応じたメンバー用キー設定、Linuxへの導入、relay起動、keep-alive設定、初期管理者承認を進める。トークンやキーは非表示の秘密入力欄で扱う。最後にDMとグループで応答を確認する。

## 変更履歴

- 2026-12-23: 初回登録

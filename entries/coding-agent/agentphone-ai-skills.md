---
name: "AgentPhone for Claude Code"
genre: "coding-agent"
url: "https://github.com/AgentPhone-AI/skills"
flags: ["unverified"]
risk_notes: "元投稿の無料米国番号取得、贈与クレジット限定、カード不要、期限についてREADMEでは確認できない。対象はClaude Code用で、Museでの利用条件も不明。READMEは番号購入機能を説明している。 GitHub APIでライセンスを確認できていません。"
repo: "AgentPhone-AI/skills"
stars: 969
forks: 66
open_issues: 5
size_kb: 135
language: "unknown"
created: "2026-03-15"
updated: "2026-11-13"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/jarvis11x/status/2134846223102197993"]
fetched_at: "2026-12-21T13:46:55.904653+00:00"
---

# AgentPhone for Claude Code

## 出来ること

- READMEによると、音声エージェントと電話番号の管理、発信、SMSの閲覧、返信通知、Webhook設定、利用量確認、音声一覧の取得が可能。

## 目的・背景

- Claude CodeからAgentPhone APIをMCP経由で利用するためのスキル。着信・発信やSMSの処理を想定している。

## 依存関係

- Claude Code、スキルのインストールに使うnpx、AgentPhoneの認証が必要。MCPまたはAPIキーを利用する。

## 実行条件

- 推奨経路はホスト型MCPへのブラウザーOAuth認証。RESTやスクリプト化したMCPにはAGENTPHONE_API_KEYを使用する。READMEにOSや料金条件の明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは `npx skills.sh install agentphone` で導入し、OAuth認証またはAPIキー設定を行う。利用例は `/agentphone create an agent called My Assistant and buy it a phone number`。番号購入を含むため、料金条件を確認してから利用する。

## 変更履歴

- 2026-12-22: 初回登録

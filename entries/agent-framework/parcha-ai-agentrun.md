---
name: "AgentRun"
genre: "agent-framework"
url: "https://github.com/Parcha-ai/agentrun"
flags: ["unverified"]
risk_notes: "コードレビュー1件18セントという結果は作者の事例報告。READMEでは30件のPRでの比較を説明しているが、詳細な検証条件は添付資料だけでは不明。"
repo: "Parcha-ai/agentrun"
stars: 1416
forks: 128
open_issues: 214
size_kb: 260403
language: "JavaScript"
created: "2026-09-23"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Alexvx_nft/status/2122032189386985827"]
fetched_at: "2026-12-21T12:42:09.720412+00:00"
---

# AgentRun

## 出来ること

- READMEによると、Claude Code、Codex、OpenCode、piを利用し、実行結果からメモ・スキル・ワークフローを残せる。実行の永続化、承認、支出上限、実行状況の管理にも対応する。

## 目的・背景

- エージェントが毎回同じ資料調査や計画を繰り返す際のトークン消費を抑えることを目的とする。作者はコードレビューが1件1ドルから18セントになったと報告している。

## 依存関係

- ローカル起動にはNode.js 24.22.3以上が必要。新規エージェントにはChatGPTのサインインまたは対応するモデルキーを使用する。Dockerが稼働していればシェル付きサンドボックスを利用できる。

## 実行条件

- READMEのローカル手順はmacOSまたはLinux向け。既存のClaude CodeやCodexは現在の設定とサインインを利用して接続できる。匿名テレメトリはAGENTRUN_TELEMETRY=0またはDO_NOT_TRACK=1で無効化できる。ライセンスはApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. macOSまたはLinuxで `npx @parcha/agentrun` を実行する。
2. ブラウザーでパスワードを設定し、ChatGPTでサインインするかモデルキーを登録する。
3. TemplatesからKYB due diligenceを適用し、会社名とウェブサイトを入力して実行する。
4. ReportとLearningタブを確認する。

## 変更履歴

- 2026-12-22: 初回登録

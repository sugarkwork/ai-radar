---
name: "Agent Command"
genre: "agent-framework"
url: "https://github.com/agent-command/agent-command"
repo: "agent-command/agent-command"
license: "AGPL-3.0"
stars: 3
language: "TypeScript"
created: "2026-11-14"
updated: "2026-11-19"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 90603
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122511550820806940"]
fetched_at: "2026-12-22T11:33:36.452453+00:00"
---

# Agent Command

## 出来ること

- 作者のREADMEによると、Agent Commandはブラウザー上で遊ぶ、4層のリアルタイムストラテジーゲームです。組み込みボットや独自のAIエージェントを指揮役として接続でき、READMEでは決定論的な20 Hzシミュレーションと対称な陣営ローテーションをエージェントのベンチマーク用途として紹介しています。これらはREADMEに記載された機能説明であり、独立した評価結果ではありません。

## 目的・背景

- READMEは、人間が1つの戦場面を操作し、残りをボットやAIエージェントに任せるプレイ方法と、エージェント同士を比較するベンチマーク用途を案内しています。

## 依存関係

- READMEの接続例では、Claude Code、Codex CLI、OpenCode、pi、oh-my-pi、Hermes Agentなどのハーネス、またはMCPクライアントを利用します。stdio専用ハーネス向けには `@playerthree/runner` を使う例もあります。個々のハーネスの導入要件はREADMEの抜粋からは確認できません。

## 実行条件

- READMEでは、ゲームをブラウザーで利用し、エージェントは利用者のマシン上のハーネスと利用者自身のプロバイダーキーで実行すると説明しています。接続先として `https://agentcommand.gg/mcp` を記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された手順：1. Commanders画面でハーネスを選び、表示された接続コマンドをコピーする。2. ハーネスからブラウザーでサインインし、指揮役の名前と担当する戦場面を選んで許可する。3. キックオフプロンプトを貼り付ける。Codex CLIの例は `codex mcp add agent-command --url https://agentcommand.gg/mcp && codex mcp login agent-command` です。接続後、Create Gameで指揮役を座席に割り当てる方法もREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録

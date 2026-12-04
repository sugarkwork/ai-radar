---
name: "Agent 架构实操"
genre: "coding-agent"
url: "https://github.com/ryzqi/learn-agent"
repo: "ryzqi/learn-agent"
license: "unknown"
stars: 440
language: "TypeScript"
created: "2026-08-13"
updated: "2026-09-02"
forks: 80
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 1818
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknown。READMEでは記事とコードのライセンスはリポジトリ内の実際のファイルを参照するよう案内されているが、提示資料からは確認できない。チュートリアルの対応自然言語も明記されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Ryrenz/status/2120156784732029146"]
fetched_at: "2026-11-29T14:16:11.704923+00:00"
---

# Agent 架构实操

## 出来ること

- Agent Loopを基礎に、ツール・ファイル境界、権限とHook、計画、子Agent、Skill、コンテキスト圧縮と記憶、API復旧、タスク管理、Cron、複数Agent協調、Worktree、MCPを順に扱う20章のチュートリアル。READMEによると各章に記事と実行可能なTypeScriptスナップショットがある。

## 目的・背景

- モデルの推論と実環境への作用を分け、Agent Harnessを段階的に構築する設計・実装教材。READMEは、権限や副作用の制御、長時間タスク、複数Agent協調と外部機能接続を主な課題として挙げている。

## 依存関係

- README記載の実行環境はNode.js >=20.12。依存パッケージの具体的な一覧は提示READMEでは確認できない。

## 実行条件

- Windows 11の例はPowerShellを使用する。依存関係はcode/でnpm ciにより導入する。実モデル実行には.envのOPENAI_BASE_URL、OPENAI_API_KEY、OPENAI_MODEL、OPENAI_FALLBACK_MODELが必要。READMEはオフラインテストでは認証情報やネットワークを要求しないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、code/へ移動してnpm ciを実行し、必要に応じて.env.exampleから.envを作成して設定する。章の実行例はnpm run ch01 -- --prompt "列出当前目录"。

## 変更履歴

- 2026-12-04: 初回登録

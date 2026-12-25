---
name: "Affinity MCP"
genre: "mcp-server"
url: "https://github.com/aboalrejalai/affinity-mcp"
repo: "aboalrejalai/affinity-mcp"
stars: 14
forks: 1
open_issues: 0
size_kb: 374
language: "JavaScript"
created: "2026-10-18"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 8
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2136354521831870944"]
fetched_at: "2026-12-25T11:02:38.560797+00:00"
---

# Affinity MCP

## 出来ること

- READMEによると、Affinity by Canvaの内蔵MCPサーバーとJavaScript SDKを通じ、エージェントから写真編集、ベクターデザイン、文字・レイアウト、書き出しなどを操作するSkillを提供する。Claude Code、Cursor、Codex向けプラグインを同梱。画像生成系の一部コマンドはREADMEで「docs, not yet run」とされ、実行確認済みの機能とは区別されている。

## 目的・背景

- READMEでは、Affinityを操作するエージェントに手順や知識を与え、編集可能な文書上で作業を反復できるようにするプロジェクトと説明されている。Skillには作業ループ、安全ルール、APIリファレンス、実行に基づくレシピが含まれると記載。

## 依存関係

- Affinity by Canvaの内蔵MCPサーバーとJavaScript SDKを利用する。Codex向けのstdioブリッジは依存関係なしとREADMEに記載。

## 実行条件

- README記載では、Affinity by Canvaの2026年4月リリース以降でMCPを有効にし、アプリを終了して再起動する。Codexのstdioブリッジを使う場合はNode.js 18以降。MCPサーバーはAffinity起動中に利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AffinityのSettings > Model Context ProtocolでAffinity MCPを有効にしてアプリを再起動する。利用するエージェントに対応するプラグインをREADMEの手順で追加し、Affinityで文書を開いてエージェントに作業を依頼する。

## 変更履歴

- 2026-12-25: 初回登録

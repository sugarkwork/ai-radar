---
name: "riglint"
genre: "coding-agent"
url: "https://github.com/tony-sha/riglint"
repo: "tony-sha/riglint"
license: "MIT"
stars: 0
language: "TypeScript"
created: "2026-12-21"
updated: "2026-12-24"
forks: 1
open_issues: 0
commits_30d: 35
commit_cadence: "daily"
commits_90d: 35
size_kb: 1435
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。実機での動作、監査結果の有効性、トークン削減効果は独立確認していない。READMEの提示範囲ではNode.jsの必要バージョン、対応OS、対応言語の範囲を確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/xuliang198241/status/2137247138266399129"]
fetched_at: "2026-12-28T01:16:34.686977+00:00"
---

# riglint

## 出来ること

- READMEでは、CLAUDE.md、AGENTS.md、.cursorrules、GEMINI.md、Windsurf、Pi、OpenCode、Copilot、MCP設定、複数エージェントのSKILL.mdを対象に、コンテキスト量、Skillの起動条件の衝突、指示の矛盾、参照切れ、エージェント間の設定差分を静的監査すると説明されています。実行トレースの分析、MCPプロキシ記録、Claude Codeフック、Codex execストリームのアダプター、トレース監視、MCP/Skillの明示的プローブも案内されています。

## 目的・背景

- エージェント設定や実行記録の問題を検出し、コンテキスト予算や設定の整合性を確認するための監査ツールとしてREADMEに記載されています。READMEはトークン消費や問題検出への効果を説明していますが、その効果は独立実測していません。

## 依存関係

- READMEはゼロ依存と記載しています。詳細な依存関係の内訳は提示範囲から確認できません。

## 実行条件

- READMEに記載された実行方法は npx @tony-sha/riglint、npx skills add tony-sha/riglint、Claude Codeプラグイン、Pi拡張、npx -y @tony-sha/riglint mcp です。MCPサーバーはstdioで、既定では読み取り専用と説明されています。必要なNode.jsバージョンや対応OSは提示範囲から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- インストールせず実行する場合は `npx @tony-sha/riglint`。プロジェクトを監査する場合は `riglint [dir]` または `riglint scan [dir]`。MCPサーバーとして起動する場合は `npx -y @tony-sha/riglint mcp`。トレースを分析する場合は `riglint trace <trace.jsonl> [dir]` とREADMEに記載されています。

## 変更履歴

- 2026-12-28: 初回登録

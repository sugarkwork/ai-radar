---
name: "Sentry Toolkit"
genre: "mcp-server"
url: "https://github.com/getsentry/toolkit"
repo: "getsentry/toolkit"
license: "unknown"
stars: 1013
language: "TypeScript"
created: "2025-03-29"
updated: "2026-12-25"
forks: 209
open_issues: 492
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 76720
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADMEではリポジトリのライセンスが確認できない。AI検索ツールには対応するLLMプロバイダーの設定が必要で、利用にはSentry APIのレート制限が適用される。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136439818020077639"]
fetched_at: "2026-12-26T04:17:46.242702+00:00"
---

# Sentry Toolkit

## 出来ること

- Sentry MCPはSentry APIのミドルウェアとして、コーディング支援エージェント向けの開発・デバッグ用ツールを提供する。READMEでは、エラー、issue、trace、performanceに関するClaude Codeプラグインの委譲例と、stdioおよびリモート接続を案内している。AI検索ツールは自然言語のクエリをSentryのクエリ構文に変換する機能として説明されている。

## 目的・背景

- READMEによると、ツール選択と優先順位はSentryの全機能を扱う汎用MCPサーバーではなく、人間が関与するコーディングエージェントの開発ワークフローとデバッグ用途を主眼に設計されている。

## 依存関係

- AI検索ツール（search_errors、search_traces、search_logs、search_issuesなど）の利用には、OpenAI、Azure OpenAI、Anthropic、OpenRouterのいずれかのLLMプロバイダー設定が必要。複数のプロバイダーキーを設定する場合はEMBEDDED_AGENT_PROVIDERの指定が必要。MCP接続にはSentryへの認証も必要で、CLIログインまたはトークンを使う方法が記載されている。

## 実行条件

- 本番のリモートサービスはhttps://mcp.sentry.devとして案内されている。stdio接続はSentry CLIの`sentry mcp`コマンド、または旧来の`npx @sentry/mcp-server`で起動する方法が記載されている。セルフホスト環境ではSENTRY_HOST等を設定できる。AI検索用プロバイダーを設定しなくても、それ以外のツールは動作するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLI経由のstdio接続例：`curl https://cli.sentry.dev/install -fsS | bash`でCLIを導入し、`sentry auth login`でログイン後、`claude mcp add sentry -- sentry mcp`を実行する。ほかのクライアントではMCPサーバーのcommandを`sentry`、argsを`["mcp"]`に設定する例が示されている。

## 変更履歴

- 2026-12-26: 初回登録

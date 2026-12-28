---
name: "Langfuse Codex Plugin"
genre: "coding-agent"
url: "https://github.com/langfuse/codex-observability-plugin"
repo: "langfuse/codex-observability-plugin"
license: "MIT"
stars: 44
language: "TypeScript"
created: "2026-06-03"
updated: "2026-12-23"
forks: 48
open_issues: 24
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 254
archived: false
flags: ["unverified"]
risk_notes: "有効化するとプロンプト、ツール入出力、画像などREADME記載のトレース対象がLangfuseへアップロードされます。機密情報を含むセッションでは、記録対象と保存先を確認してください。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2125534887231008909"]
fetched_at: "2026-12-28T18:36:02.509772+00:00"
---

# Langfuse Codex Plugin

## 出来ること

- CodexのセッションテレメトリーをLangfuseへ送信し、エージェントのターン、モデル生成、reasoning summary、システムプロンプト、ツール呼び出し、画像、サブエージェントのスレッド、Skills、トークン使用量をトレースします。Langfuse Cloudまたはセルフホスト版を利用できます。

## 目的・背景

- Codexの実行状況やモデル生成、ツール利用、トークン使用量をLangfuseで確認するためのプラグインです。READMEでは、トレースにはプロンプトやツールの入出力などが含まれ、Langfuseへアップロードされると説明されています。

## 依存関係

- Codex 0.143以降、Node.js 22以降、PATH上のnpm CLIが必要です。Langfuse Cloud、またはセルフホスト版Langfuse 3.95.0以降に対応するとREADMEに記載されています。

## 実行条件

- プラグインを追加し、Codex設定でhooksを有効にしてプラグインを有効化した後、Codexを再起動します。初回はCodexの「Hooks need review」からLangfuseのStop hookを確認して信頼する必要があります。READMEによると、hookを信頼するまではトレースはアップロードされません。トレース送信は設定ファイルまたは環境変数で明示的に有効化し、Langfuseの公開キーと秘密キーを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `codex plugin marketplace add langfuse/codex-observability-plugin` を実行します。
2. `~/.codex/config.toml` またはプロジェクトの `.codex/config.toml` で `[features]` の `hooks = true` と `[plugins."tracing@codex-observability-plugin"]` の `enabled = true` を設定します。
3. Codexを再起動し、`/hooks` からLangfuse Stop hookを確認して信頼します。
4. `~/.codex/langfuse.json` またはプロジェクトの `.codex/langfuse.json` に `enabled`、`public_key`、`secret_key` を設定します。代わりに `TRACE_TO_LANGFUSE`、`LANGFUSE_PUBLIC_KEY`、`LANGFUSE_SECRET_KEY` などの環境変数も使えます。

## 変更履歴

- 2026-12-28: 初回登録

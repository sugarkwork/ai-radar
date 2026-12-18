---
name: "Claude Agent SDK for Python"
genre: "agent-framework"
url: "https://github.com/anthropics/claude-agent-sdk-python"
repo: "anthropics/claude-agent-sdk-python"
license: "MIT"
stars: 8820
language: "Python"
created: "2025-06-11"
updated: "2026-12-17"
forks: 1542
open_issues: 750
commits_30d: 55
commit_cadence: "daily"
commits_90d: 100
size_kb: 2690
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/deanwperkins/status/2120509133463986668"]
fetched_at: "2026-12-18T05:10:33.021234+00:00"
---

# Claude Agent SDK for Python

## 出来ること

- 公式READMEによると、PythonからClaude Codeを問い合わせる非同期API `query()` と、双方向の対話に加えてカスタムツールやフックを扱う `ClaudeSDKClient` を利用できます。Python関数をインプロセスのMCPサーバーとして登録する例や、ツール実行前にコマンドを判定するフックの例も掲載されています。

## 目的・背景

- Claude Agent SDKをPythonから利用するためのリポジトリです。READMEは、通常の外部MCPサーバーと同じアプリケーション内で動くSDK MCPサーバーの併用例も示しています。

## 依存関係

- READMEの前提条件はPython 3.10以上です。READMEによると、Claude Code CLIはパッケージに同梱され、既定で利用されます。

## 実行条件

- READMEでは `pip install claude-agent-sdk` によるインストールと、`anyio.run(main)` から非同期の `query()` を呼び出す基本例が示されています。システムに別途インストールしたCLIや特定のCLIパスを使う設定例もあります。カスタムツールとフックの例は `ClaudeSDKClient` を使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以上の環境で `pip install claude-agent-sdk` を実行します。
2. `from claude_agent_sdk import query` と `import anyio` を記述します。
3. 非同期関数内で `async for message in query(prompt="What is 2 + 2?"):` のように問い合わせ、`anyio.run(main)` で実行します。

この手順とコード例は公式READMEに掲載されたものです。

## 変更履歴

- 2026-12-18: 初回登録

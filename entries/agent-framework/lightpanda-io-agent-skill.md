---
name: "Lightpanda Skill for LLM Agents"
genre: "agent-framework"
url: "https://github.com/lightpanda-io/agent-skill"
flags: ["unverified"]
risk_notes: "投稿にあるChrome比の速度・メモリ値、無料利用の条件、GitHubスター数は、この候補リポジトリのREADMEでは確認できません。READMEはLightpandaの性能を「fast」と説明していますが、数値やベンチマーク条件は示していません。"
repo: "lightpanda-io/agent-skill"
stars: 170
forks: 18
open_issues: 2
size_kb: 156
language: "Shell"
created: "2026-02-05"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 31
commits_90d: 83
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Luckhaybt/status/2135638537743556626"]
fetched_at: "2026-12-24T01:32:17.995529+00:00"
---

# Lightpanda Skill for LLM Agents

## 出来ること

- READMEは、Lightpandaをデータ抽出とWeb自動化向けのヘッドレスブラウザと説明しています。用途別のインターフェースとして、エージェント操作・フォーム入力向けのMCP server、単発抽出向けのCLI fetch、Playwright/Puppeteer向けのCDP server、Selenium等向けのWebDriver server、自然言語タスクやPandaScript作成向けのAgent mode、決定的な再実行向けのSaved scripts (PandaScript)を挙げています。PandaScriptは `lightpanda run` で実行し、LLM呼び出しなしで再生すると記載されています。出典: https://github.com/lightpanda-io/agent-skill

## 目的・背景

- このリポジトリは、LLMエージェントにLightpandaの各インターフェースと使い分けを教えるスキルです。READMEによると、Lightpanda Cloudは、バイナリをインストールできない、またはプロセスを常駐できないエージェント向けにMCP server、CDP server、HTTP APIをホストします。出典: https://github.com/lightpanda-io/agent-skill

## 依存関係

- スキルの追加にはREADME記載の例で `npx skills add lightpanda-io/agent-skill` を使います。ブラウザをローカル利用する場合はLightpandaバイナリも必要で、READMEには `bash scripts/install.sh` による導入例があります。MCP serverは任意のインターフェースで、MCPクライアント設定例では `lightpanda` コマンドを起動します。出典: https://github.com/lightpanda-io/agent-skill

## 実行条件

- README記載のプラットフォームはLinux (x86_64, aarch64)、macOS (x86_64, arm64)、Windows (WSL2経由)です。出典: https://github.com/lightpanda-io/agent-skill

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例: 1. `npx skills add lightpanda-io/agent-skill` を実行し、対象エージェントと `lightpanda` スキルを選びます。PandaScriptも使う場合は `pandascript` も選びます。2. Lightpandaバイナリを `bash scripts/install.sh` で導入します。3. MCPを利用する場合は、クライアント設定に `{"mcpServers":{"lightpanda":{"command":"lightpanda","args":["mcp"]}}}` を追加します。READMEにはClaude Code向けの別導入例として `/plugin marketplace add lightpanda-io/agent-skill` と `/plugin install lightpanda@lightpanda` もあります。出典: https://github.com/lightpanda-io/agent-skill

## 変更履歴

- 2026-12-24: 初回登録

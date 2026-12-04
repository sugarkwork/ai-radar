---
name: "Secure MCP Tunnel client"
genre: "mcp-server"
url: "https://github.com/openai/tunnel-client"
repo: "openai/tunnel-client"
license: "Apache-2.0"
stars: 670
language: "Go"
created: "2025-12-10"
updated: "2026-12-02"
forks: 148
open_issues: 9
commits_30d: 31
commit_cadence: "daily"
commits_90d: 100
size_kb: 13397
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RealMarvelX/status/2120439968631820683"]
fetched_at: "2026-12-02T05:58:29.358874+00:00"
---

# Secure MCP Tunnel client

## 出来ること

- ローカルまたはプライベートネットワーク上のMCPサーバーを実行する環境のそばで動作し、OpenAIホストのMCPトンネル経由でChatGPT、Codex、Responses API、AgentKitから接続できるようにします。MCPサーバーを公開インターネットに置かずに接続する構成です。READMEには稼働状態確認用の`/healthz`、`/readyz`、`/metrics`、`/ui`も記載されています。

## 目的・背景

- 受信ファイアウォールルールの追加やMCPサーバーの公開エンドポイントを承認できない環境で、プライベートなMCPサーバーをOpenAIの対応製品から利用するためのクライアントです。CLIのほかGo SDKがあり、別プロセスのサーバーに接続する方法とGoプロセス内に組み込む方法が案内されています。

## 依存関係

- README記載のGo SDK組み込み例では、Go MCP SDK（`github.com/modelcontextprotocol/go-sdk/mcp`）を使用します。CLIのその他の依存関係はREADMEでは確認できません。

## 実行条件

- READMEでは、実行環境にランタイムAPIキーとトンネルIDを設定するデモ手順、およびHomebrewによるmacOS向けインストールを案内しています。通常の接続設定や対応環境の詳細はREADMEからリンクされているオンボーディング・設定資料を参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrew対応のmacOSでは`brew install openai/tools/tunnel-client`でインストールし、`tunnel-client --version`でバージョンを確認した後、`tunnel-client help quickstart`でガイド付きセットアップを開始します。READMEは未署名の直接ダウンロードZIPがGatekeeperにブロックされる場合があるとして、チェックの回避ではなく公式Homebrew tapからのインストールを案内しています。

## 変更履歴

- 2026-12-04: 初回登録

---
name: "google-trends-for-agent"
genre: "mcp-server"
url: "https://github.com/meka-im/google-trends-for-agent"
repo: "meka-im/google-trends-for-agent"
license: "MIT"
stars: 1108
language: "TypeScript"
created: "2026-11-25"
updated: "2026-12-31"
forks: 10
open_issues: 5
commits_30d: 66
commit_cadence: "daily"
commits_90d: 100
size_kb: 3035
archived: false
flags: ["unverified"]
risk_notes: "Googleとは無関係の非公式プロジェクト。READMEによると、未文書化のGoogle Trends公開エンドポイントを利用し、変更・停止の可能性があり、利用がGoogleの利用規約に抵触する場合がある。README記載の性能・料金・精度は独立検証していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/TheArthiAI/status/2130206751119307070"]
fetched_at: "2027-01-02T03:16:09.669662+00:00"
---

# google-trends-for-agent

## 出来ること

- READMEでは、CLIの `snapshot`、`ask`、`compare`、`now` コマンドと、MCPツールとして `trends_snapshot`、`trends_ask`、`trends_compare`、`trends_now` を案内している。検索トレンド、関連クエリ、READMEが「calibrated daily search volume estimates」と呼ぶ推定値をJSONで取得する構成。

## 目的・背景

- READMEは、相対値の推移を返すpytrendsの代替として、AIエージェント、CLI、MCPクライアントから利用できるツールを掲げている。推定検索量は64件のGoogle Adsアンカーで校正すると説明している。

## 依存関係

- READMEのクイックスタートはNode.js 20以上を指定。`npx`経由の実行またはnpmからのグローバルインストールを案内している。

## 実行条件

- READMEのMCP設定例は、ローカルで `npx -y -p google-trends-for-agent gtfa-mcp` を起動する方式。READMEはClaude Code、Cursor、Codex、Windsurfなどでの設定例を案内している。Google Trendsの未文書化公開エンドポイントを使うため、README自身が変更・停止や利用規約上の可能性を注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上の環境で `npx -y -p google-trends-for-agent gtfa snapshot Sora --geo US --json --pretty` を実行する。MCP利用時はREADMEの設定例に従い、`command` を `npx`、`args` を `["-y", "-p", "google-trends-for-agent", "gtfa-mcp"]` として登録する。

## 変更履歴

- 2027-01-02: 初回登録

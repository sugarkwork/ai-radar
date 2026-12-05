---
name: "Ix"
genre: "coding-agent"
url: "https://github.com/ix-infrastructure/Ix"
repo: "ix-infrastructure/Ix"
license: "Apache-2.0"
stars: 1159
language: "TypeScript"
created: "2026-03-03"
updated: "2026-11-23"
forks: 99
open_issues: 82
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 19235
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119660504117559499"]
fetched_at: "2026-11-23T04:15:34.665481+00:00"
---

# Ix

> 出典の確認日時: 2026-11-23 04:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- リポジトリをtree-sitterで解析し、シンボル・呼び出し・importを抽出してローカルのシステムグラフとして保存する。CLIから `ix explain`、`ix trace`、`ix impact` などで構造を照会でき、stdio MCPサーバーを通じてMCP対応クライアントからも利用できる。READMEでは、作者の開発作業でグラフ照会によりトークン使用量が30〜99.7%減ったと報告しているが、内部測定であり公開ベンチマークではない。

## 目的・背景

- コードベースの構造を検索やプロンプト内のファイル貼り付けだけに頼らず、永続するグラフから人やコーディングエージェントが照会できるようにすることを目的としている。

## 依存関係

- ローカルバックエンドはDocker上で動作し、ArangoDBとmemory layerを使用する。READMEの導入説明ではNode.js 22以上、Git、ripgrep、DockerおよびDocker Composeが必要とされている。

## 実行条件

- README記載の対象はWindows、macOS、Linux。macOS/Linuxはcurlまたはwgetを使うターミナルから導入でき、WindowsはNode.js 22以上とDocker Desktopを事前に用意する。CLIの事前ビルド版はApple Silicon macOS、Linux x86-64/arm64、Windows x86-64向けで、Intel MacはHomebrewによるソースビルドが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは `curl -fsSL https://ix-infra.com/install.sh | sh`、WindowsではREADMEのPowerShellインストーラーを実行して導入し、対象リポジトリで `ix map .` を実行する。MCP連携は `ix mcp install` で登録できる。手動登録例として `codex mcp add ix-memory -- ix mcp` が示されている。

## 変更履歴

- 2026-12-05: 初回登録

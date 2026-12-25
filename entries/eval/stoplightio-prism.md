---
name: "Prism"
genre: "eval"
url: "https://github.com/stoplightio/prism"
repo: "stoplightio/prism"
stars: 5095
forks: 417
open_issues: 147
size_kb: 14421
language: "TypeScript"
created: "2016-03-18"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 4
commits_90d: 15
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136122980727935039"]
fetched_at: "2026-12-25T05:27:23.587722+00:00"
---

# Prism

## 出来ること

- OpenAPI仕様からHTTPモックサーバーを起動する。検証プロキシを介して実装済みAPIと仕様の不一致を調べる。OpenAPI 2.0、3.0、3.1とPostman Collectionsをサポートする。

## 目的・背景

- API実装が完成する前に仕様に基づく応答を試し、実装後はHTTP通信を仕様と照合するためのツール。CLI単体またはCIで利用できる。

## 依存関係

- セルフホスト版はNode.jsとnpmを使用して導入する。

## 実行条件

- READMEの手順はOpen Source Prism 3.x向け。Node.js 18.20.1以上を要求する。Dockerで外部からモックに接続する場合は、READMEではmockコマンドに -h 0.0.0.0 を指定するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install -g @stoplight/prism-cli で導入する。prism mock にOpenAPI仕様のURLまたはファイルを指定して起動する。検証時は prism proxy に仕様ファイルと実APIのURLを指定する。

## 変更履歴

- 2026-12-25: 初回登録

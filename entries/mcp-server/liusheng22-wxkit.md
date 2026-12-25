---
name: "wxkit"
genre: "mcp-server"
url: "https://github.com/liusheng22/wxkit"
flags: ["unverified"]
risk_notes: "投稿の「38個のMCPツール」は添付READMEでは確認できない。MCP起動時には平文のチャットDBコピーが生成される。Agentへの結果送信や年報の絵文字取得では外部通信が発生し得る。"
repo: "liusheng22/wxkit"
stars: 340
forks: 140
open_issues: 1
size_kb: 1612
language: "Rust"
created: "2026-12-02"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 56
commits_90d: 56
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133541274313429392"]
fetched_at: "2026-12-25T04:05:08.340516+00:00"
---

# wxkit

## 出来ること

- 微信のチャット、連絡先、朋友圈、公式アカウント、收藏の検索・統計、メディア抽出、データ出力、容量管理を提供すると作者は説明している。CLIとMCPから利用でき、CodexやClaude Codeなどとの連携例がある。清掃対象の事前確認と隔離後の復元に対応し、完全削除後は復元できない。

## 目的・背景

- ローカルの微信データをAgentから検索・整理するためのツール。会話の出典付き確認、写真付きオフライン出力、年間レポートなどの利用例が掲載されている。

## 依存関係

- ソースビルドにはRust 1.89以上が必要。付属Skillの導入にはNode.jsが必要。MCP利用時はwxkit実行ファイルを検出できるクライアントを使用する。

## 実行条件

- 作者によればmacOS、Windows、Linux上のデスクトップ微信4.xが対象。キャッシュ、索引、出力ファイルには平文が含まれ得る。MCPの事前読み込みはWXKIT_MCP_WARMUP=0で無効化できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法でCLIを導入し、wxkit --versionで確認する。wxkit accounts --jsonでアカウントを確認後、wxkit status --jsonを実行する。複数アカウントの場合はwxkit status --wxid <账号目录名> --jsonを使う。MCP対応クライアントにはmcpServers.wxkitのcommandをwxkit、argsを["mcp"]として設定する。

## 変更履歴

- 2026-12-25: 初回登録

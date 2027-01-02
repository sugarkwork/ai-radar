---
name: "Mnemosyne"
genre: "agent-framework"
url: "https://github.com/mnemosyne-oss/mnemosyne"
repo: "mnemosyne-oss/mnemosyne"
license: "MIT"
stars: 3887
language: "Python"
created: "2026-04-05"
updated: "2027-01-01"
forks: 382
open_issues: 185
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12953
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値はREADME記載の過去バージョンの結果で、現行版では再実行されていない。READMEの手順や効果について、この確認では独立した実機検証をしていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130150500964139141"]
fetched_at: "2027-01-02T07:56:36.009320+00:00"
---

# Mnemosyne

## 出来ること

- READMEでは、Mnemosyneを各種エージェント向けのメモリ層として紹介している。MCP連携またはPython SDKで利用し、記憶の保存・検索を行う例がある。Hermes Agent向けにはMCPとプラグインの連携が記載されている。

## 目的・背景

- READMEは、外部サービスを必要としないSQLiteベースのメモリ層を掲げ、Hermesを優先しつつ複数のエージェントフレームワークから使えるとしている。これはREADME上の説明であり、独立検証結果ではない。

## 依存関係

- READMEの説明ではSQLiteを使用し、基本インストールは `pip install mnemosyne-memory`。追加機能を含むインストール方法として `pip install "mnemosyne-memory[all]"` も掲載されている。

## 実行条件

- READMEにはPython 3.10+の記載がある。CLIを隔離venv内に入れた場合は、そのvenvを有効化するか、venv内の実行ファイルを使うよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install mnemosyne-memory` を実行する。
2. MCPクライアントでは、設定の `mcpServers` に `mnemosyne` を登録し、`command` を `mnemosyne`、`args` を `["mcp"]` とする。
3. Python SDKでは `from mnemosyne import remember, recall` を読み込み、`remember("User prefers dark mode interfaces")` で保存し、`recall("user preferences")` で検索する。

## 変更履歴

- 2027-01-02: 初回登録

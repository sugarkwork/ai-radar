---
name: "fcode"
genre: "coding-agent"
url: "https://github.com/ftooling/fcode"
repo: "ftooling/fcode"
stars: 197
forks: 4
open_issues: 0
size_kb: 3669
language: "Rust"
created: "2026-12-17"
updated: "2026-12-21"
archived: false
license: "AGPL-3.0"
commits_30d: 20
commits_90d: 20
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2134560943082291513"]
fetched_at: "2026-12-21T06:59:55.211604+00:00"
---

# fcode

## 出来ること

- Rust製のコーディングエージェント。CLI、Ratatui TUI、Tauri v2 Desktop、MCP、ACP、複数エージェントの /swarm を提供するとREADMEは説明する。LINE#HASH による編集とチェックポイント、プロバイダー接続に対応するとされる。性能値は作者の測定報告で、独立検証は未実施。

## 目的・背景

- 単一のデーモンが追記専用SQLiteジャーナルを管理し、各画面やクライアントの状態を同期する設計。READMEのベンチマークはv1.0.2の結果で、v1.0.3では再測定していない。

## 依存関係

- ソース導入にはRust 1.90+とCargoを使用。READMEではPython、Node、Electronを必要としないと説明する。モデル接続には対応プロバイダーの環境変数キーまたはローカルサーバーを利用する。

## 実行条件

- Linux、macOS、Windows向けの導入手順が掲載されている。Windows Desktop用インストーラーはv1.0.3のリリースで案内されている。UIロケールは英語とトルコ語。ライセンスはREADME上でAGPL-3.0-or-later。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはHomebrew、Scoop、Cargoおよびインストールスクリプトを案内する。導入後、`fcode doctor` でバイナリ、データディレクトリ、プロバイダーキーを確認し、`fcode` で現在のワークスペースのTUIを起動する。単発実行は `fcode run "..."`。

## 変更履歴

- 2026-12-22: 初回登録

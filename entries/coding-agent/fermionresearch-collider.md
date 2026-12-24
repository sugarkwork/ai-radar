---
name: "Fermion Collider"
genre: "coding-agent"
url: "https://github.com/fermionresearch/collider"
repo: "fermionresearch/collider"
stars: 13
forks: 0
open_issues: 1
size_kb: 214
language: "Python"
created: "2026-12-23"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 24
commits_90d: 24
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2135840229189955905"]
fetched_at: "2026-12-24T10:55:20.076995+00:00"
---

# Fermion Collider

## 出来ること

- OpenAI互換サーバーに接続するエージェントCLI。対話セッションや単発タスクの実行、Pythonツールの追加、MCPサーバー接続に対応するとREADMEに記載されています。

## 目的・背景

- READMEは、Fermion ColliderをNeutrino-2向けのオープンソースエージェントインターフェースと説明しています。既存のOpenAI互換ローカルサーバーにも接続できます。

## 依存関係

- READMEによると、通常のインストールは `pip install -U fermion-research` で、ColliderとNeutrino-2ランタイムをまとめて導入します。開発用チェックアウトは `pip install -e .` で導入し、`collider-dev` は追加パッケージ不要と記載されています。

## 実行条件

- README記載のNeutrino-2実行環境はApple silicon Mac、またはNVIDIA GPU搭載のLinux x86_64です。Collider自体は既存のOpenAI互換サーバーにも接続できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install -U fermion-research` を実行します。2. `collider` で対話セッションを開始するか、`collider "Inspect this directory and run the unit tests"` の形式で単発タスクを実行します。既存サーバーを使う場合は `collider --no-autostart` を指定します。Pythonツールは `register_tools(registry)` を定義したファイルを `--tool-module` で読み込み、MCPサーバーは `--mcp-config` で設定ファイルを指定します。

## 変更履歴

- 2026-12-24: 初回登録

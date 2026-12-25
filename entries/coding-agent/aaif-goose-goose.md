---
name: "goose"
genre: "coding-agent"
url: "https://github.com/aaif-goose/goose"
repo: "aaif-goose/goose"
license: "Apache-2.0"
stars: 58235
language: "Rust"
created: "2024-08-23"
updated: "2026-12-25"
forks: 6844
open_issues: 679
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1010433
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hey_SpencerAI/status/2123746365696323695"]
fetched_at: "2026-12-25T22:47:40.656023+00:00"
---

# goose

## 出来ること

- 公式READMEによると、gooseはコーディング、調査、文章作成、自動化、データ分析向けの汎用エージェント。macOS・Linux・Windows向けデスクトップアプリまたはCLIで利用でき、MCP経由でツールやデータに接続できる。ローカルモデルを直接読み込む方法と、85超のモデルプロバイダーへの接続が案内されている。ACP経由では、アプリからgooseをサブプロセスとして起動し、プロンプト、応答ストリーム、ツール操作、権限要求をやり取りできる。

## 目的・背景

- READMEでは、oi-kitをエージェント構築用の再利用可能なRustコンポーネント群、gooseをoi-kitで構築された完成済みエージェントとして説明している。gooseはAAIF（Linux Foundation）に属すると記載。

## 依存関係

- READMEの案内では、利用開始時にモデルを設定する。モデルはローカルで直接読み込むか、対応プロバイダーに接続する。

## 実行条件

- READMEに記載されたデスクトップアプリの対象OSはmacOS、Linux、Windows。CLIのインストール例はシェルから公式リポジトリのstableリリーススクリプトを実行する方式。oi-kitはalphaとされ、依存関係に合う版のドキュメントを使うよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI手順は、`curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh | bash`でインストールし、その後Quickstartに従ってモデルを設定してセッションを開始する。ACPを使うアプリでは`goose acp`をサブプロセスとして起動する。

## 変更履歴

- 2026-12-25: 初回登録

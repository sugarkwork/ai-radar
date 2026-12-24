---
name: "Atuin"
genre: "coding-agent"
url: "https://github.com/atuinsh/atuin"
repo: "atuinsh/atuin"
stars: 33095
forks: 1106
open_issues: 418
size_kb: 97775
language: "Rust"
created: "2020-10-04"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135740963561799842"]
fetched_at: "2026-12-24T05:28:54.892505+00:00"
---

# Atuin

## 出来ること

- シェル履歴を検索し、コマンドの実行時刻・所要時間・終了コード・作業ディレクトリなどで絞り込める。Claude Code、Codex、OpenCodeなどのエージェントセッションについて、プロンプト・返信・ツール呼び出しを検索し、会話を再開できるとREADMEは説明している。履歴はSQLiteにローカル保存され、オフラインで利用可能。同期は任意で、Atuin Cloudまたはセルフホストの同期サーバーを利用できる。

## 目的・背景

- READMEでは、シェル履歴を探して再利用すること、複数マシンやエージェント間で過去の作業履歴を検索・再開することを用途として説明している。

## 依存関係

- READMEに具体的な依存パッケージの記載なし。

## 実行条件

- README記載の対応シェルはZsh、Bash、fish、Nushell、Xonsh、PowerShell。履歴機能の導入例はシェルからインストーラーを実行し、`atuin setup`後にシェルを再起動する手順。履歴・Threadsはアカウントなしでもローカルで利用でき、同期は任意。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、`curl --proto '=https' --tlsv1.2 -LsSf https://setup.atuin.sh | sh`を実行する。起動したセットアップで記録対象と既存履歴の取り込みを選び、シェル履歴を有効にした場合はシェルを再起動する。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "Magic Scraper"
genre: "other"
url: "https://github.com/Abomination81/magic-scraper"
repo: "Abomination81/magic-scraper"
license: "MIT"
stars: 541
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 69
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1973
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/stretchcloud/status/2136450640301990371"]
fetched_at: "2026-12-26T02:48:54.311347+00:00"
---

# Magic Scraper

## 出来ること

- READMEによると、Webページ、API、文書からJSONおよびCSVを作成できます。複数ページのカタログ収集、欠落行の確認、中断した実行の再開に対応すると説明されています。CLIでの実行と、MCP経由でAIアシスタントに接続する方法が案内されています。

## 目的・背景

- READMEは、取得結果を要求した範囲内で観測した内容として報告し、ログイン画面、レート制限、異なる商品が返る場合もあると説明しています。利用者は閲覧許可のあるソースを使用するよう案内されています。

## 依存関係

- READMEのオフライン例ではPython 3.11以上とGitを使用し、インストール後の実行にブラウザー、APIキー、ネットワーク接続は不要と記載されています。動的ページの読み込みにはChromiumのインストールが案内されています。

## 実行条件

- READMEにはPython 3.11以上、Gitを使ったインストール手順があります。WindowsではPowerShellでPython仮想環境を作る例も示されています。MCPサーバーは標準入力・標準出力で通信し、クライアントからインストール済みのmagic-scraper-mcpを起動する設定例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のオフライン例: リポジトリをcloneし、プロジェクトのディレクトリへ移動してPython仮想環境を作成・有効化し、`python -m pip install .`、続けて`python -m examples.offline_demo`を実行します。

## 変更履歴

- 2026-12-26: 初回登録

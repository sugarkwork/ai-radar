---
name: "SpannerCG"
genre: "coding-agent"
url: "https://github.com/cloudspannerecosystem/spannercg"
repo: "cloudspannerecosystem/spannercg"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿の「Token消費を最大50%削減」「ツール呼び出しを最大65%削減」という効果は、提示されたREADMEでは確認できません。README抜粋に言語サポートの詳細が含まれず、対応言語も未確認です。"
stars: 461
forks: 19
open_issues: 24
size_kb: 13337
language: "TypeScript"
created: "2026-11-30"
updated: "2026-12-17"
archived: false
commits_30d: 31
commits_90d: 31
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/CY160909/status/2134782145692684694"]
fetched_at: "2026-12-21T05:54:40.685917+00:00"
---

# SpannerCG

## 出来ること

- READMEによると、チームで共有するコードグラフを通じて、登録済みリポジトリのソース、呼び出し経路、変更の影響範囲をエージェントから調べられます。ローカルにcloneしていない登録済みリポジトリも対象にできます。投稿にあるToken消費・ツール呼び出し削減率はREADMEで確認できた機能説明とは分けて扱います。

## 目的・背景

- READMEでは、プラットフォームチームが各リポジトリを一度indexして共有Spannerインスタンスに公開し、エンジニアのエージェントが同じグラフを利用する構成として説明されています。エンジニア側ではローカルindexを行わず、登録済みリポジトリを利用できます。

## 依存関係

- READMEでは共有構成にGoogle Cloud Spannerを使用し、ローカル単体構成にはSpanner Omniを使用できるとしています。個人利用者の接続手順ではGoogle Cloud認証と、プラットフォームチームから付与されるroles/spanner.databaseReader権限が必要です。

## 実行条件

- README記載ではNode.js 22.16以降が必要です。共有インスタンスの利用にはプラットフォームチームによるリポジトリ登録と、Google Cloudの接続情報・権限が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 個人利用者は、READMEの手順に従い `gcloud auth application-default login` の後に `spannercg connect` を実行し、プラットフォームチームから得たGoogle Cloud project、Spanner instance、registry databaseを入力します。続いて登録済みリポジトリをエージェントで開いて質問できます。CLIを使う場合はNode.js 22.16以降を用意し、`npm i -g @google-cloud/spannercg`、`spannercg --version` の順に実行します。

## 変更履歴

- 2026-12-21: 初回登録

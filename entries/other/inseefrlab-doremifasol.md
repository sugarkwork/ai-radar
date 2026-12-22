---
name: "DoReMIFaSol"
genre: "other"
url: "https://github.com/InseeFrLab/DoReMIFaSol"
repo: "InseeFrLab/DoReMIFaSol"
license: "MIT"
stars: 36
language: "R"
created: "2020-04-19"
updated: "2026-12-21"
forks: 13
open_issues: 11
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 35
size_kb: 83875
archived: false
flags: ["unverified"]
risk_notes: "READMEのWIP表示では、初期開発中で安定した一般公開版はまだないとされている。Sirene APIの利用にはInsee APIへのアクセス設定と認証トークンが必要。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:46:59.252988+00:00"
---

# DoReMIFaSol

## 出来ること

- Inseeが公開するデータファイルをダウンロードしてRに取り込み、Melodi経由のデータも取得できる。Sirene APIを問い合わせて結果をRで受け取る機能もREADMEに記載されている。READMEの説明では、サイト上でのデータ検索、ダウンロード、解凍、インポートといった作業をまとめて扱う。

## 目的・背景

- InseeのデータをRで取得し、分析に使うまでの作業を簡単にするためのRパッケージ。READMEには、人口センサス、Filosofi、雇用統計などのデータ取得例がある。

## 依存関係

- READMEの例では、インストールに`remotes`を使い、データ処理例で`tidyverse`と`ggplot2`も読み込んでいる。パッケージの依存関係全体は、提供されたREADME本文から確認できない。

## 実行条件

- Rで利用する。READMEのインストール例は`remotes::install_github("InseeFrLab/doremifasol", build_vignettes = TRUE)`。Sirene APIの例では、Insee APIのアクセス設定を行い、認証トークンを環境変数`INSEE_API_TOKEN`に設定してRセッションを再初期化する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rで`remotes::install_github("InseeFrLab/doremifasol", build_vignettes = TRUE)`を実行してインストールする。例として、`library(doremifasol)`の後に`telechargerDonnees("DS_PRENOMS")`で名前データを取得できる。Sirene APIを使う場合は、先にInsee APIのアクセスを設定し、トークンを`INSEE_API_TOKEN`に設定してから、`telechargerDonnees("SIRENE_SIRET", argsApi = list(q = "dateCreationUniteLegale:2020-01-01"))`を実行する。

## 変更履歴

- 2026-12-22: 初回登録

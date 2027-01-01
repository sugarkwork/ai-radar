---
name: "jev-wrapped"
genre: "other"
url: "https://github.com/gaborishka/jev-wrapped"
repo: "gaborishka/jev-wrapped"
license: "MIT"
stars: 5
language: "JavaScript"
created: "2026-09-19"
updated: "2026-09-21"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 70
archived: false
flags: ["unverified"]
risk_notes: "READMEの処理時間・費用・精度に関する数値は作者の説明で、独立した実測として確認していない。README自身も判定の誤りを説明しており、結果はチャンネルへの断定ではなく確認の手がかりとして扱うよう記載している。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137904187614646449"]
fetched_at: "2027-01-01T00:03:26.343304+00:00"
---

# jev-wrapped

## 出来ること

- 公開Telegramチャンネルの投稿を読み込み、Jevで投稿種別、広告、クリックベイト、感情的圧力を判定して、過去12か月の割合や月ごとの推移などをカードに表示する。投稿が約1,500件を超える場合は期間全体に分散してサンプリングする。カードはPNGでダウンロードできる。

## 目的・背景

- 公開チャンネルの投稿内容や広告などの構成を概観するためのツール。READMEは、結果を判定や断定ではなく、チャンネルを詳しく確認するきっかけとして扱うよう説明している。

## 依存関係

- JevのAPIキーが必要。TypeSafe APIまたはOpenRouter Decisions APIを利用できる。開発依存はwranglerで、READMEではWorker本体に依存関係はないとしている。

## 実行条件

- Node.js 22以降。ローカル実行にはJev APIキーを.envに設定してnpm run devを実行する。公開時はCloudflare WorkerとD1を使い、wranglerでデプロイする手順がREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、npm installを実行。READMEの手順に従って.env.exampleから.envを作成し、TypeSafeまたはOpenRouterのキーを設定してnpm run devを実行する。ブラウザーでチャンネル名、@name、またはt.meリンクを入力する。

## 変更履歴

- 2027-01-01: 初回登録

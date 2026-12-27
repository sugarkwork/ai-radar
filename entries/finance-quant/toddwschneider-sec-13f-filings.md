---
name: "SEC 13F Filings"
genre: "finance-quant"
url: "https://github.com/toddwschneider/sec-13f-filings"
repo: "toddwschneider/sec-13f-filings"
license: "MIT"
stars: 452
language: "Ruby"
created: "2021-03-23"
updated: "2024-08-01"
forks: 97
open_issues: 10
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 236
archived: false
flags: ["unverified"]
risk_notes: "READMEは13Fが空売りを含まず、オプションも一部のみで、四半期末から通常45日後に提出されると説明している。SECは提出内容の正確性・完全性を保証せず、アプリもSECデータを概ねそのまま扱う。README記載のデータ開始は2014年。投稿の「機関の資金の流れ」を完全に把握できるという趣旨は、13Fの限界を踏まえて解釈する必要がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137115049101771197"]
fetched_at: "2026-12-27T10:40:52.602981+00:00"
---

# SEC 13F Filings

## 出来ること

- SEC EDGARから13Fデータを取得して処理し、機関投資家の保有報告を閲覧できる。READMEには、提出一覧、報告内容、四半期比較、銘柄保有の推移、特定期に銘柄を保有していた運用者の表示例が記載されている。

## 目的・背景

- 13F報告を閲覧しやすくする13f.infoのコード。フロントエンドに加え、13F保有報告をリレーショナルデータベースで管理する用途にも使えると作者は説明している。

## 依存関係

- README記載の主要な依存関係はRuby、PostgreSQL、Node.js、Yarn。

## 実行条件

- READMEにはRuby on Railsアプリとある。SECへのアクセス用にUser-Agentを宣言し、開発環境ではSEC_USER_AGENT環境変数を設定する。依存関係の導入とDB初期化後、rakeタスク等でデータを取り込む手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開発手順は、前提ツールを用意し、プロジェクトルートで `bundle`、`bundle exec rake db:setup`、`yarn` を実行する。その後、SEC_USER_AGENTを設定し、`bundle exec rake filings:seed_minimal_db` で少数の運用者の最近の報告を取り込む。全期間の取込には `bundle exec rake filings:import_all` が案内されている。

## 変更履歴

- 2026-12-27: 初回登録

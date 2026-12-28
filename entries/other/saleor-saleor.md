---
name: "Saleor"
genre: "other"
url: "https://github.com/saleor/saleor"
repo: "saleor/saleor"
license: "BSD-3-Clause"
stars: 23687
language: "Python"
created: "2013-02-12"
updated: "2026-12-22"
forks: 6242
open_issues: 353
commits_30d: 23
commit_cadence: "daily"
commits_90d: 83
size_kb: 253360
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137173652865167696"]
fetched_at: "2026-12-28T00:15:24.678150+00:00"
---

# Saleor

## 出来ること

- 商品カタログ、注文、顧客、販促、カート、決済などを扱うコマースAPIを提供する。READMEでは、GraphQL専用・APIのみのプラットフォームと説明されている。

## 目的・背景

- READMEは、バックエンドをAPI経由で利用・設定・拡張する構成を示し、Webhookやアプリなどによる拡張を案内している。README記載の利点には、拡張機能を独立してデプロイ・スケールできることなどがある。一方、小規模事業や少人数の開発ではサービス指向の構成が従来型より複雑に感じられる場合があるとも記載されている。

## 依存関係

- このREADMEには、Saleor本体の依存パッケージ一覧は記載されていない。ローカル開発ではDockerを使わない手順がCONTRIBUTING.mdに案内されているが、その具体的な依存条件はこのREADMEでは確認できない。

## 実行条件

- READMEは、API・ストアフロント・ダッシュボードをまとめてローカル実行する方法としてsaleor-platformを案内している。導入の具体的な手順は公式ドキュメントのDocker Compose手順を参照するよう記載。mainブランチは開発版で不安定な場合があり、安定版にはリリースまたはリリースタグを使うよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが案内する導入経路は、公式ドキュメントのDocker Compose手順を参照する方法、またはローカル開発向けのCONTRIBUTING.mdを参照する方法。Saleor Cloudを使う場合は、開発者アカウントを登録するか、`npm i -g @saleor/cli`でCLIを導入して` saleor register`を実行する案内がある。

## 変更履歴

- 2026-12-28: 初回登録

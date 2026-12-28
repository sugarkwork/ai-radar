---
name: "Spree Commerce"
genre: "other"
url: "https://github.com/spree/spree"
repo: "spree/spree"
license: "BSD-3-Clause"
stars: 15909
language: "Ruby"
created: "2008-03-10"
updated: "2026-12-27"
forks: 5344
open_issues: 244
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 403953
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137173652865167696"]
fetched_at: "2026-12-28T00:15:01.943674+00:00"
---

# Spree Commerce

## 出来ること

- READMEはSpreeをヘッドレスコマース基盤と説明し、REST API、TypeScript SDK、React管理画面、Next.jsストアフロントを案内している。マーケットプレイス向けの出品者登録、注文分割、コミッション、支払い台帳、Seller Panelや、B2B向け価格表、顧客グループ、企業・カタログ機能を紹介している。機能説明はREADMEの記述であり、個別環境での動作は確認していない。

## 目的・背景

- 商品カタログや販売チャネルを備えたコマース体験を構築するためのオープンソース基盤として紹介されている。READMEは、ヘッドレスDTC、B2B・卸売、マーケットプレイス、越境販売、オムニチャネルなどをユースケースに挙げている。

## 依存関係

- README記載のローカル導入にはNode.js 24以上、Git、起動中のDockerが必要。バックエンドはDockerイメージとして動作し、データベースが必要でPostgreSQLを推奨している。

## 実行条件

- READMEの最短導入コマンドは `npx create-spree-app@latest my-store`。セットアップはSpreeバックエンド、React管理画面、および任意でNext.jsストアフロントを構成すると説明されている。READMEは導入を「5分」と案内しているが、所要時間は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 24以上、Git、Dockerを用意してDockerを起動する。2. ターミナルで `npx create-spree-app@latest my-store` を実行する。3. セットアップ後、環境変数やインストール文書を参照して構成する。以上はREADMEに記載された手順で、実行・再現性は未確認。

## 変更履歴

- 2026-12-28: 初回登録

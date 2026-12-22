---
name: "Market Research Cockpit"
genre: "finance-quant"
url: "https://github.com/theBigGavin/marketingdashboard"
repo: "theBigGavin/marketingdashboard"
license: "MIT"
stars: 758
language: "TypeScript"
created: "2026-07-17"
updated: "2026-12-16"
forks: 112
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 13
size_kb: 13051
archived: false
flags: ["unverified"]
risk_notes: "相場データの正確性・鮮度や、各機能の実用性は独立に検証していません。READMEにある機能説明は作者による記述です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Huahuazo/status/2122635104615047354"]
fetched_at: "2026-12-22T20:36:14.598578+00:00"
---

# Market Research Cockpit

## 出来ること

- 公式READMEは、A株・香港株・米国株指数、商品・暗号資産、米国債利回り、セクターランキングと資金流入、産業チェーンのウォッチリスト、金融ニュースを一画面に表示するダッシュボードとして説明しています。AI cockpitではOpenRouterのランキングAPIを使ったトークン消費動向、LLM価格比較、モデルの価値比較などを掲載。PWA、macOS、Android TV向けの対応もREADMEに記載されています。これらは作者の説明であり、データ精度や実用性を独立に確認したものではありません。

## 目的・背景

- READMEでは、金融・産業調査向けのリアルタイム市場ダッシュボードと説明されています。フロントエンドとNode.jsのデータプロキシで構成し、公開市場データの複数エンドポイントを集約してキャッシュする設計が記載されています。

## 依存関係

- README記載の主な構成はReact 19、Vite 7、TypeScript 5.9、Tailwind CSS 3.4、Node.js 22.13以降です。データ取得にはTencent Quotes、Sina Finance、Eastmoney、Wallstreetcn、CNBC、Binance、iwencai、OpenRouter rankings、Artificial Analysis API、TrakToken RSSなどを挙げています。READMEでは多くのエンドポイントはAPIキー不要としていますが、iwencai、OpenRouter、Artificial Analysis向けのキー設定項目も記載されています。

## 実行条件

- READMEはNode.js 22.13以降を掲示しています。開発起動はリポジトリをcloneし、`npm install`の後に`npm run dev`を実行する手順です。Dockerでは`docker build -t mrd .`、続けて`docker run -p 3000:3000 mrd`と記載されています。READMEはDocker起動についてAPIキー・データベース不要と説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/theBigGavin/marketingdashboard && cd marketingdashboard`を実行します。2. `npm install`を実行します。3. `npm run dev`で開発サーバーを起動します。Dockerを使う場合は、リポジトリ内で`docker build -t mrd .`、`docker run -p 3000:3000 mrd`の順に実行します。手順はいずれも公式READMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録

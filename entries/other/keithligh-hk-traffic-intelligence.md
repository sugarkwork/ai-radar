---
name: "HK Traffic Intelligence"
genre: "other"
url: "https://github.com/keithligh/hk-traffic-intelligence"
repo: "keithligh/hk-traffic-intelligence"
license: "MIT"
stars: 154
language: "TypeScript"
created: "2026-09-29"
updated: "2026-11-20"
forks: 34
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 3891
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2132447772108362105"]
fetched_at: "2026-12-26T16:56:41.366196+00:00"
---

# HK Traffic Intelligence

## 出来ること

- READMEによると、香港の交通情報を地図上にまとめ、港湾トンネルの所要時間、主要道路の評価・速度、道路工事・交通規制、境界管理所の待ち時間、天文台の警報・気温・降雨、MTR・Light Rail・バス・フェリーの情報を表示する。READMEは、経路計画は行わず、各機関が公開する数値を並べて確認できるようにするサイトと説明している。

## 目的・背景

- 香港政府機関や交通事業者が公開するオープンデータを集約し、交通・天気・公共交通の状況を同じ地図で確認するためのダッシュボード。表示対象とデータ出典の対応表がREADMEに掲載されている。機能説明はREADME記載に基づき、独立した実機検証は行っていない。

## 依存関係

- README記載の構成はNext.js、React、MapLibre GL、Tailwind CSS。

## 実行条件

- READMEではNode.js 22が必要とされている。公開サイトはCloudflare Worker上で動作すると記載。ローカル開発コマンドとしてnpm run dev、Cloudflare向け開発サーバーとしてnpm run dev:vinextが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/keithligh/hk-traffic-intelligence.git`、`cd hk-traffic-intelligence`、`npm install`、`npm run dev`。Node.js 22が必要。

## 変更履歴

- 2026-12-26: 初回登録

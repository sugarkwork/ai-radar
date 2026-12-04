---
name: "基估宝-实时基金估值"
genre: "finance-quant"
url: "https://github.com/hzm0321/real-time-fund"
repo: "hzm0321/real-time-fund"
license: "AGPL-3.0"
stars: 1800
language: "JavaScript"
created: "2026-01-31"
updated: "2026-12-03"
forks: 511
open_issues: 19
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 25
size_kb: 16162
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述に基づく機能説明であり、推定値の正確性や外部データ源の可用性は独立確認していない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/fhwofjow51260/status/2120505558377832770"]
fetched_at: "2026-12-03T07:17:30.906688+00:00"
---

# 基估宝-实时基金估值

## 出来ること

- READMEでは、基金コードから単位純価値・推定純価値・盤中の推定騰落率を表示し、基金上位10銘柄の盤中値動きを追跡すると説明している。持ち分・取得原価、売買記録、定投計画の管理、自選・グループ分け、並べ替え、JSONのインポート／エクスポート、更新間隔設定（5〜300秒）にも対応すると記載。Supabase連携を構成すると複数端末間のデータ同期が可能とされる。

## 目的・背景

- 基金の推定値と重倉銘柄の動きを追跡し、保有情報や取引を管理するためのWebアプリ。READMEはNext.js製で、PC・モバイル向けの画面を備え、GitHub Pagesなどの静的環境への配置に対応すると説明している。

## 依存関係

- README記載の技術スタックはNext.js（App Router）とネイティブCSS。基金推定値は天天基金のJSONP、重倉データは東方財富のHTML解析、株価情報は騰訊財経のスクリプト注入で取得するとしている。任意機能のクラウド同期にはSupabaseが必要。

## 実行条件

- ローカル開発はNode.js環境で依存関係をnpm installし、env.exampleを.env.localにコピーして設定後、npm run devを実行する手順。ログイン・フィードバック・GAを使わない場合は対応する環境変数を省略可能とREADMEにある。Supabase同期を使う場合はSupabase設定とデータベース初期化SQLが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：git clone https://github.com/hzm0321/real-time-fund.git、cd real-time-fund、npm install、cp env.example .env.local、npm run dev。Supabase同期を利用する場合は、READMEのSupabase設定とdoc/supabase.sqlによる初期化も行う。

## 変更履歴

- 2026-12-04: 初回登録

---
name: "Mobicat's Jewels"
genre: "3d-motion"
url: "https://github.com/shaarmander/mobicats-jewels"
repo: "shaarmander/mobicats-jewels"
stars: 125
forks: 38
open_issues: 0
size_kb: 2623811
language: "JavaScript"
created: "2026-11-17"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 23
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130029579830276349"]
fetched_at: "2027-01-02T06:50:18.916244+00:00"
---

# Mobicat's Jewels

## 出来ること

- ブラウザーで指輪の設定、宝石、金属を選び、バンドの断面・幅・厚さやパヴェの配置を編集できます。デザインとカメラ視点を含むリンクを共有し、レンダリング画像を保存できます。READMEではカメラ、トラッキングモデル、リング描画はローカルで動作すると説明されています。

## 目的・背景

- 同じカラット重量で異なるカットを比較し、スタジオ照明下でリングを回転表示できる、無料のブラウザーベースのリングデザイナー／ジュエリービューアーとして説明されています。

## 依存関係

- ローカル開発にはNode.js 22とnpmが必要です。README記載のオフライン資産パイプラインにはGemmo Studioのソースツリーが必要で、再構築処理に応じてBlender 5、meshoptimizer、NumPy、SciPyを使います。

## 実行条件

- READMEでは `npm ci` と `npm run dev` で開発サーバーを起動する手順が示されています。Three.js／WebGL 2を使うと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22とnpmを用意し、リポジトリで `npm ci`、続けて `npm run dev` を実行します。README記載の本番ビルド手順は `npm run build` です。

## 変更履歴

- 2027-01-02: 初回登録

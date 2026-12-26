---
name: "Kehribar Kahve — Scroll-driven Coffee Scrollytelling Site"
genre: "link-inspiration"
url: "https://github.com/berkayozdmr21/coffee-scrollytelling-site"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できず、利用・改変・再配布の条件は不明。READMEによるとページ本文はトルコ語で、ブランド情報・連絡先・住所はプレースホルダー。記載された機能や動作は独立検証していない。 GitHub APIでライセンスを確認できていません。"
repo: "berkayozdmr21/coffee-scrollytelling-site"
stars: 3
forks: 0
open_issues: 0
size_kb: 4872
language: "JavaScript"
created: "2026-11-26"
updated: "2026-11-26"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132370000228864335"]
fetched_at: "2026-12-26T18:45:15.821643+00:00"
---

# Kehribar Kahve — Scroll-driven Coffee Scrollytelling Site

## 出来ること

- READMEによると、Canvas 2Dと素のJavaScriptで、豆が割れて挽かれ、抽出されてラテアートになる場面をスクロールに同期して描画する。進行に合わせて説明パネルを切り替え、粒子演出、低性能端末向けの軽量モード、prefers-reduced-motion時の静止画面とカード表示も備える。問い合わせフォームの内容はSQLiteに保存され、管理画面から一覧・既読化・削除ができると記載されている。

## 目的・背景

- コーヒー豆からラテまでの流れを、スクロールに沿った演出と文章で紹介する単一ページのプロモーションサイト。画像やアニメーションライブラリに依存せずCanvas 2Dでシーンを描く構成としてREADMEに説明されている。

## 依存関係

- README記載の構成は、フロントエンドがHTML・CSS・vanilla JavaScript、サーバーがNode.jsとExpress、保存先が組み込みのnode:sqlite。Google FontsとOpenStreetMapの地図はインターネット接続を要する。

## 実行条件

- READMEではNode.js 22.5以上が必要。npm install後、env.exampleを.envにコピーしてADMIN_PASSWORDを設定し、npm startで起動する手順が示されている。管理画面はADMIN_PASSWORDが空の場合は無効と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、1) Node.js 22.5以上を用意、2) npm install、3) env.exampleを.envにコピーしてADMIN_PASSWORDを設定、4) npm start。アニメーションの長さはweb/css/style.cssの.scene、タイミングはweb/js/scene.js冒頭のAYARオブジェクトで調整し、URLに?p=0.5を付けると指定進行位置をプレビューできると記載されている。

## 変更履歴

- 2026-12-26: 初回登録

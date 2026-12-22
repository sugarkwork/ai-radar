---
name: "Hover.css"
genre: "other"
url: "https://github.com/IanLunn/Hover"
repo: "IanLunn/Hover"
license: "unknown"
stars: 29413
language: "SCSS"
created: "2014-01-02"
updated: "2023-10-28"
forks: 5569
open_issues: 49
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 994
archived: false
flags: ["unverified"]
risk_notes: "測定データでライセンスはunknown。READMEのライセンス節の内容も提示された資料では確認できないため、利用条件は要確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135239681390592237"]
fetched_at: "2026-12-22T17:42:12.648532+00:00"
---

# Hover.css

## 出来ること

- リンク、ボタン、ロゴ、SVG、画像などにCSS3のホバー効果を適用できる。CSS・Sass・LESS版がある。READMEによると、効果を自分のスタイルシートへコピーするか、Hover.cssのスタイルシートを参照して使う。

## 目的・背景

- READMEは、多数のCSS3ホバー効果を提供し、要素へ適用したり、変更したり、着想の参考にしたりできると説明している。単一または少数の効果だけを使う場合は、全体のCSSを読み込まず効果をコピーする方法を推奨している。

## 依存関係

- READMEの利用手順では、CSSファイルを参照するか必要な効果をコピーする。アイコン効果の例ではFontAwesomeを使っているが、v2.3.0以降は他のアイコンライブラリや画像も使えると記載されている。

## 実行条件

- READMEによると、効果の一部はCSS3のトランジション、アニメーション、変形、疑似要素に依存し、古いブラウザーでは完全に動作しない場合がある。記載上、トランジションとアニメーションはIE 10未満、変形はIE 9未満、生成コンテンツはIE 8未満で非対応。Gruntは開発補助で必須ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：1) Hover.cssを入手する。2) `css/hover.css` から使いたい効果（例ではGrow）を探す。3) CSSを自分のスタイルシートへコピーする。4) 対象HTML要素に `hvr-grow` クラスを付ける。複数の効果を使う場合は `hover-min.css` を配置し、HTMLの`<head>`で参照してから対象要素へ効果クラスを付ける方法も示されている。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "Spectral.js"
genre: "other"
url: "https://github.com/rvanwijnen/spectral.js"
repo: "rvanwijnen/spectral.js"
license: "MIT"
language: "HTML"
created: "2023-04-03"
updated: "2026-01-01"
archived: false
stars: 1371
forks: 35
open_issues: 4
size_kb: 1859
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Yarad_ai/status/2133222306436526375"]
fetched_at: "2026-12-26T00:37:41.064217+00:00"
---

# Spectral.js

## 出来ること

- 色をKubelka–Munk理論に基づいて混合するJavaScriptライブラリ。色の混合、2色間のパレット生成、複数色のグラデーション取得に加え、GLSL版では2〜4色の混合と色ごとのtinting strength設定を扱う。

## 目的・背景

- READMEでは、RGBの加算・線形ブレンドではなく、顔料による光の吸収と散乱をモデル化して色混合を行う設計として説明されている。実際の顔料の見え方への近似を目指すという効果は作者の説明であり、独立した評価結果は確認していない。

## 依存関係

- READMEはnpmでの導入方法として `npm install spectral.js` を示している。追加の依存パッケージはREADMEに記載されていない。

## 実行条件

- JavaScriptライブラリとして利用し、HTMLから `spectral.js` を読み込む例がある。GLSL版はシェーダーでの利用を想定している。対応ブラウザーや具体的なバージョン要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `spectral.js` を導入し、`new spectral.Color('#002185')` のようにColorを作成する。例えば2色を `spectral.mix([color1, 0.5], [color2, 0.5])` に渡して混合できる。

## 変更履歴

- 2026-12-26: 初回登録

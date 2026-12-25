---
name: "visx"
genre: "other"
url: "https://github.com/airbnb/visx"
repo: "airbnb/visx"
stars: 21149
forks: 787
open_issues: 177
size_kb: 16763
language: "TypeScript"
created: "2017-03-15"
updated: "2026-06-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135925427957088533"]
fetched_at: "2026-12-25T02:38:46.596163+00:00"
---

# visx

## 出来ること

- Reactで独自のチャートを構築するための低レベルな可視化コンポーネントを提供する。READMEでは、形状、グループ、スケール、サンプルデータを組み合わせたSVG棒グラフの実装を示している。

## 目的・背景

- D3の計算機能とReactのDOM更新を組み合わせ、必要なパッケージを選んで独自のチャートや再利用可能なチャートライブラリを構築する。アニメーションは組み込みの対象外で、作者はReact向けアニメーションライブラリを利用できると説明している。

## 依存関係

- READMEによると内部の計算にはD3を使用する。棒グラフの例では @visx/mock-data、@visx/group、@visx/shape、@visx/scale と React を使用する。

## 実行条件

- READMEはvisx v4にReact 18または19が必要と明記している。Preact利用時は react と react-dom を preact/compat にエイリアスし、React 18/19のpeer dependency範囲を満たすよう設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存のReact環境で `npm install --save @visx/mock-data @visx/group @visx/shape @visx/scale` を実行する。READMEのUsageを参照し、データから scaleBand と scaleLinear で座標を計算し、Group と Bar をSVG内に配置する。

## 変更履歴

- 2026-12-25: 初回登録

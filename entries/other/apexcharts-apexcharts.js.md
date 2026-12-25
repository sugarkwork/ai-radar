---
name: "ApexCharts"
genre: "other"
url: "https://github.com/apexcharts/apexcharts.js"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはライセンスをRevenue-basedと表示している。具体的な収益条件は取得範囲では確認できない。v6の機能・性能は作者の説明であり、独立実測は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "apexcharts/apexcharts.js"
stars: 15211
forks: 1395
open_issues: 257
size_kb: 250752
language: "JavaScript"
created: "2018-07-24"
updated: "2026-12-17"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135925427957088533"]
fetched_at: "2026-12-25T02:38:55.461013+00:00"
---

# ApexCharts

## 出来ること

- 折れ線、棒、円、ヒートマップ、ローソク足などのグラフを描画できる。READMEではSSR、TypeScript型定義、キーボード操作、複数チャートの連動を説明している。

## 目的・背景

- ダッシュボードやデータ量の多いUIに対話型グラフを組み込むためのライブラリ。

## 依存関係

- READMEによれば実行時依存はなく、React、Vue、D3を必須としない。Reactなどの公式ラッパーは別リポジトリで提供される。

## 実行条件

- JavaScript環境で利用する。npmまたはCDNから導入できる。Node.jsやブラウザの最低対応バージョンは取得範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install apexcharts` で導入する。`import ApexCharts from 'apexcharts'` で読み込み、描画先要素と `chart`、`series`、`xaxis` の設定をコンストラクターに渡す。生成したインスタンスの `render()` を呼ぶ。

## 変更履歴

- 2026-12-25: 初回登録

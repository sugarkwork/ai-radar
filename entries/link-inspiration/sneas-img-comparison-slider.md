---
name: "img-comparison-slider"
genre: "link-inspiration"
url: "https://github.com/sneas/img-comparison-slider"
repo: "sneas/img-comparison-slider"
license: "MIT"
stars: 886
language: "TypeScript"
created: "2019-07-31"
updated: "2026-11-04"
forks: 60
open_issues: 25
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 50759
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2137504941988253702"]
fetched_at: "2026-12-28T17:13:18.470732+00:00"
---

# img-comparison-slider

## 出来ること

- 前後の画像をスライダーで比較するWeb Component。水平・垂直方向、初期位置、ホバー時の自動スライド、キーボード操作、ハンドルのみのドラッグを属性で設定でき、位置変更時にslideイベントを発火する。

## 目的・背景

- 画像比較UIをWebページに組み込むためのコンポーネント。元投稿では、オンライン画像編集画面を構成するオープンソース部品の一つとして画像比較用途で紹介されている。

## 依存関係

- READMEはブラウザーがECMAScript 2015、Custom Elements v1、Shadow DOM v1、CSSカスタムプロパティに対応することを要件としている。古いブラウザー向けにはBabelやPolyfillの利用方法が案内されている。

## 実行条件

- CDNまたはNPM経由で利用できる。HTMLではJavaScriptとCSSを読み込み、<img-comparison-slider>内にslot="first"とslot="second"を指定した画像を配置する。React、Angular、Vue 2、Vue 3向けの案内もREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのHTML例に従い、https://cdn.jsdelivr.net/npm/img-comparison-slider@8/dist/index.js と https://cdn.jsdelivr.net/npm/img-comparison-slider@8/dist/styles.css を読み込む。<img-comparison-slider>の中に、比較前画像を<img slot="first" src="before.jpg">、比較後画像を<img slot="second" src="after.jpg">として置く。

## 変更履歴

- 2026-12-28: 初回登録

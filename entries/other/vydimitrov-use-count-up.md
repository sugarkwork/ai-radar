---
name: "use-count-up"
genre: "other"
url: "https://github.com/vydimitrov/use-count-up"
repo: "vydimitrov/use-count-up"
stars: 439
forks: 14
open_issues: 7
size_kb: 1019
language: "TypeScript"
created: "2019-11-04"
updated: "2026-09-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135324772015947954"]
fetched_at: "2026-12-22T17:30:56.962644+00:00"
---

# use-count-up

## 出来ること

- ReactまたはReact Nativeで、数値を指定した開始値から目標値までカウントアップ／ダウンするアニメーションを表示する。READMEにはコンポーネントとフック、開始・終了値、秒単位のduration、桁区切りや小数点の書式指定、完了時の繰り返し設定などが説明されている。

## 目的・背景

- 宣言的なAPIで数値カウントアニメーションを組み込むためのライブラリ。READMEはReact Native対応、SSR互換性、tree-shaking対応を特徴として挙げている。

## 依存関係

- READMEに依存パッケージ一覧や必要なReactのバージョンは記載されていない。

## 実行条件

- READMEではReactとReact Nativeでの利用を案内し、React NativeではCountUpをTextコンポーネントで囲む例を示している。iOSとAndroidのReact Native対応、およびSSR互換性をREADMEが掲げている。具体的なバージョン要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `yarn add use-count-up` を実行する。2. Reactコンポーネントから `CountUp` を読み込み、例として `<CountUp isCounting end={1320} duration={3.2} />` を表示する。React Nativeでは `CountUp` を `Text` で囲む。フックを使う場合は `useCountUp({ isCounting: true, end: 1320, duration: 3.2 })` を呼び出して返された `value` を表示する。

## 変更履歴

- 2026-12-22: 初回登録

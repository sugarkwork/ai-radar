---
name: "react-range"
genre: "other"
url: "https://github.com/tajo/react-range"
repo: "tajo/react-range"
license: "MIT"
stars: 872
language: "TypeScript"
created: "2019-02-04"
updated: "2024-08-07"
forks: 100
open_issues: 24
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2800
archived: false
flags: ["unverified"]
risk_notes: "リポジトリ情報では最終更新が2024-08-07で、直近30日・90日のコミットはいずれも0件。現行環境での動作や保守状況は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137043656989114782"]
fetched_at: "2026-12-27T18:58:05.132081+00:00"
---

# react-range

## 出来ること

- READMEによると、水平・垂直の範囲スライダーを作成でき、単一または複数のつまみ、負数・小数、RTL、タッチ操作、キーボード操作に対応すると説明されています。トラックやつまみの描画を呼び出し側で定義できます。

## 目的・背景

- 価格帯などの範囲選択UIに使えるReactコンポーネントです。見た目のスタイルを固定せず、利用側で描画を定義する設計とREADMEに記載されています。

## 依存関係

- READMEは「No dependencies」と説明しています。Reactを使った導入例が掲載されています。

## 実行条件

- READMEには `pnpm add react-range` による導入例とReact・TypeScriptの使用例があります。対応するReactやNode.jsのバージョン要件は、提示されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pnpm add react-range` で追加します。
2. `Range` とReactをimportします。
3. `values`、`min`、`max`、`step`、`onChange`を設定し、`renderTrack` と `renderThumb` で表示要素を返します。READMEには値50を初期値にした最小例があります。

## 変更履歴

- 2026-12-27: 初回登録

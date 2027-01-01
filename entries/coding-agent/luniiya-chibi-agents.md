---
name: "chibi-agents"
genre: "coding-agent"
url: "https://github.com/luniiya/chibi-agents"
repo: "luniiya/chibi-agents"
license: "MIT"
language: "TypeScript"
created: "2026-12-28"
updated: "2026-12-29"
forks: 1
open_issues: 0
commits_30d: 50
commit_cadence: "daily"
commits_90d: 50
size_kb: 2589
archived: false
flags: ["unverified"]
risk_notes: "Qwen Classicとその衣装はCC BY-NC-SA 4.0で、商用利用不可。READMEはMIT対象と区別しており、商用プロジェクトではmitOnlyフィルターの利用を案内している。"
stars: 2
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138726892111065273"]
fetched_at: "2027-01-01T13:20:07.126705+00:00"
---

# chibi-agents

## 出来ること

- AIエージェント向けのピクセルスプライト、アニメーション、装着アイテム、吹き出し素材を提供する。公式READMEによると、スタジオで色を調整し、対応するアイテムを装着してプレビューできる。クリップ単位またはキャラクターの全アニメーションをZIPで出力でき、エクスポートには `sheet.png`、`animation.json`、`sprite.json`、README、1x・4x・8xの透過PNGが含まれる。アニメーションJSONにはフレーム時間、ループ設定、終了後の遷移先が記録される。

## 目的・背景

- READMEは、アプリやエージェントの画面に使えるコミュニティ制作のピクセル素材ライブラリとして説明している。素材データはパッケージに同梱され、取得時の追加フェッチは不要と記載されている。

## 依存関係

- スタジオをローカルでプレビューする手順としてBunを案内し、`bun install && bun run dev` を示している。配布ZIPには依存不要のCanvasレンダラーとReactコンポーネントが含まれるとREADMEに記載されている。

## 実行条件

- パッケージ利用例はBunでのインストールとTypeScriptからの利用を示す。エクスポートしたスプライトシートはフレームを個別に描画し、`tickMs`間隔で再生する形式。READMEは補間を無効にする描画設定も案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- スタジオを開いてエージェントを選び、色を調整するかウェアラブルを追加する。クリップの「Download ZIP」、キャラクター全クリップの「Download All Animations ZIP」、またはギャラリーの「Download All (MIT)」から出力する。コード側で使う場合は `bun add github:luniiya/chibi-agents` を実行し、`getSprite`、`clipsFor`、`renderClip` などを利用する。

## 変更履歴

- 2027-01-01: 初回登録

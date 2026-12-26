---
name: "Canvas UI"
genre: "3d-motion"
url: "https://github.com/DavidHDev/canvas-ui"
repo: "DavidHDev/canvas-ui"
license: "unknown"
stars: 6113
language: "TypeScript"
created: "2026-07-16"
updated: "2026-12-02"
forks: 309
open_issues: 6
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 27
size_kb: 37284
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Yarad_ai/status/2133222306436526375"]
fetched_at: "2026-12-26T00:35:13.789744+00:00"
---

# Canvas UI

## 出来ること

- Canvas上で動く、フレームワーク非依存のインタラクティブなコンポーネント集。流体シミュレーション、シェーダー効果、3Dシーンなどを、既存のHTMLインターフェース上または単独で描画する。WebGL（GLSL）と、vgpu経由のWebGPU（WGSL）を選べる。

## 目的・背景

- READMEでは、38個以上のクリエイティブなコンポーネントを提供し、React、Solid、Preact、Vue、Svelte、vanilla向けのビルドを用意すると説明。コンポーネントのソースをshadcn互換レジストリからプロジェクトへ取り込み、編集して使う方式。

## 依存関係

- READMEによると、WebGLビルドはオブジェクト系エフェクトを除き依存関係なし。WebGPUビルドはvgpuを使用する。

## 実行条件

- WebGPUビルドには対応ブラウザーが必要。README記載の対応条件はChrome/Edge 113以降、Safari 26以降（iOS 26）、Firefox 141以降。WebGPUが利用できない場合、ラップしたコンテンツはそのまま表示される。Live HTML効果の完全な描画にはHTML-in-canvas APIが必要で、READMEはChrome 157以降を記載し、未対応ブラウザーではフォールバックを説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx shadcn@latest init` を実行していない場合は先に初期化し、例として `npx shadcn@latest add @canvas-ui/liquid-react` でLiquidコンポーネントを追加する。`react` は `solid`、`preact`、`vue`、`svelte`、`vanilla` に置き換え可能。追加したソースを `components/canvasui/` から読み込み、ページ内容を `<Liquid>` で囲む。

## 変更履歴

- 2026-12-26: 初回登録

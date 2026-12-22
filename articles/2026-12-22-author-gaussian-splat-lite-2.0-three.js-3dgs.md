---
name: "Gaussian Splat Lite 2.0 | スプラットをシェーダーで動かせるThree.js向け3DGSレンダラー"
genre: "3d-motion"
url: "https://3dnchu.com/archives/gaussian-splat-lite/"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ymt3d/status/2135170147975663749"]
fetched_at: "2026-12-22T14:22:40.838654+00:00"
---

# Gaussian Splat Lite 2.0 | スプラットをシェーダーで動かせるThree.js向け3DGSレンダラー

## テーマ

- Three.jsのシーンで3D Gaussian Splattingを描画し、シェーダーでスプラットの位置・大きさ・色を変更するライブラリの紹介。記事から公式デモとGitHubにアクセスできる。

## 著者の主張

- 記事は、WGSL・GLSL・TSLによる変形、変形後の位置を使ったGPUソートと選択、JavaScriptからのスプラット生成を紹介している。風に揺れる木や水面を描く公式作例を挙げている。

## 裏取り・注意点

- 公式READMEはシェーダー編集、GPUピッキング、配列からの生成、WebGPU/WebGL2対応を記載している。導入は npm install gaussian-splat-lite three。Three.js r188以降が必要。ソース開発にはNode.js 22.12以降、Rust、wasm32-unknown-unknownが必要とされる。ライセンスはApache 2.0。描画性能や各環境での動作は独立実測していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 3D人の記事、William Liu氏の公式リポジトリREADME。公式デモはREADMEから参照可能。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "Clipen"
genre: "other"
url: "https://github.com/wrong-nebula/clipen"
repo: "wrong-nebula/clipen"
license: "unknown"
stars: 73
language: "Rust"
created: "2026-12-06"
updated: "2026-12-09"
forks: 5
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 4621
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・性能に関する記述は作者による説明で、独立した実機検証は未確認です。リポジトリのライセンスは確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132762594913943695"]
fetched_at: "2026-12-26T10:22:58.819407+00:00"
---

# Clipen

## 出来ること

- READMEによると、Clipenは2DベクターCAD・イラスト制作エンジンです。NURBSや円錐曲線、塗り・線・グラデーション・マスクを扱い、PNGをベクター化できます。CLI、WASM、Browser Studio、MCP serverを提供し、SVG、PDF、DXF、PNGなどへ出力できます。これらはREADMEに記載された機能であり、独立した動作確認は未確認です。

## 目的・背景

- READMEは、宣言的なClipen-Pipe言語を使い、SVGパス文字列を手書きする作業を置き換えることを目的として説明しています。自己交差や曲率のlint機能もREADMEに記載されています。

## 依存関係

- READMEは外部Rust crateへの依存がないと説明しています。別環境での依存関係やビルド結果は未確認です。

## 実行条件

- READMEにはmacOS・Linux向けのインストール手順と、Windows x86_64を含む各OS向けのビルド済み配布物が記載されています。ソースからビルドする手順は`cargo build --release -p clipen-cli`です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソースビルド手順は、リポジトリをcloneし、`cd clipen`の後に`cargo build --release -p clipen-cli`を実行します。生成されたCLIの使用例として、`clipen eval --strict --out svg,pdf,dxf,png --out-dir ./out`とClipen-Pipe入力の組み合わせが掲載されています。

## 変更履歴

- 2026-12-26: 初回登録

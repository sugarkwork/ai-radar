---
name: "MaterialCraft"
genre: "3d-motion"
url: "https://github.com/storytold/materialcraft"
repo: "storytold/materialcraft"
license: "Apache-2.0"
language: "Rust"
created: "2026-11-01"
updated: "2026-11-22"
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 54255
archived: false
stars: 433
forks: 220
open_issues: 87
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119535433239433415"]
fetched_at: "2026-11-22T14:34:26.850096+00:00"
---

# MaterialCraft

> 出典の確認日時: 2026-11-22 14:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ノードグラフからプロシージャル素材を作成し、2D表示と3Dモデル上で更新を確認できます。ベースカラー、ノーマル、ラフネス、メタリック、ハイト、アンビエントオクルージョンの各マップをPNG、JPEG、TGA、BMP、WEBP、EXR、HDRで出力できます。CLI、JSON制御チャネル、MCPサーバーからメニュー操作や編集を実行する機能もREADMEに記載されています。

## 目的・背景

- 素材制作者向けのオープンソースのノードベース素材デザイナーとして紹介されています。デスクトップアプリとブラウザー版で同じUIを提供するとREADMEは説明しています。

## 依存関係

- READMEのクイックスタートはRustのCargoを使った起動例を示しています。

## 実行条件

- READMEによると、macOS、Windows、Linux、FreeBSDのネイティブ環境とWebAssembly対応ブラウザーで利用できます。デスクトップ版とCLIの例ではCargoからreleaseビルドで実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI例: `git clone https://github.com/storytold/materialcraft`、`cd materialcraft`、`cargo run --release -p materialcraft`。CLIでMCPサーバーを起動する例は `cargo run --release -p materialcraft-cli -- mcp` です。

## 変更履歴

- 2026-12-05: 初回登録

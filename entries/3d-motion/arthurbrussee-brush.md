---
name: "Brush"
genre: "3d-motion"
url: "https://github.com/ArthurBrussee/brush"
repo: "ArthurBrussee/brush"
license: "Apache-2.0"
stars: 5539
language: "Rust"
created: "2024-02-23"
updated: "2026-12-16"
forks: 376
open_issues: 57
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 25
size_kb: 178165
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「スマートフォン動画からカメラ姿勢を推定し、Blender用の watertight mesh まで作成する」という一連の処理は、このREADMEでは確認できない。READMEが示す入力はCOLMAPデータまたはNerfstudio形式のデータセットで、出力はGaussian splat。投稿の主張とREADME記載の範囲を区別して利用すること。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/kenonews/status/2132991921714823341"]
fetched_at: "2026-12-17T02:38:12.025066+00:00"
---

# Brush

## 出来ること

- Gaussian splattingを用いる3D再構成エンジン。COLMAPデータまたはNerfstudio形式のデータセットを入力として学習し、学習中にシーンを操作して描画を確認できる。PLYやcompressed PLYの表示にも対応する。READMEでは、macOS・Windows・Linux、AMD・Nvidia・IntelのGPU、Android、ブラウザで利用できると説明している。

## 目的・背景

- READMEは、リアルタイム描画における機械学習ツールの課題として、対話的な描画、動的な形状・計算、対応プラットフォーム、CUDA依存関係の配布の難しさを挙げ、BrushはWebGPU互換技術とBurnを使うと説明している。

## 依存関係

- ビルドにはRust 1.88以降が必要。追加の可視化にRerunを使う場合はrerun-cliをインストールする。Web版の開発実行にはNext.jsが使われ、WASMバンドルのビルドにはwasm-packを使う。AndroidビルドにはAndroid SDK・NDK、Rustのaarch64-linux-androidターゲット、cargo-ndkが必要。

## 実行条件

- Windows・macOS・Linuxではワークスペースのルートで `cargo run --release` を実行して最適化ビルドを作成できる。ブラウザのWebGPUはREADME記載時点でWindows・macOSのChrome 134以降に対応。WebデモはChromeとEdgeのみ対応と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust 1.88以降を用意し、リポジトリのワークスペースルートで `cargo run --release` を実行する。CLIのコマンド一覧は `brush --help` で確認でき、各コマンドに `--with-viewer` を付けるとUIも開く。

## 変更履歴

- 2026-12-17: 初回登録

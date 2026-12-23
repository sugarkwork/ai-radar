---
name: "Susuki"
genre: "coding-agent"
url: "https://github.com/Baylel-Games/susuki"
repo: "Baylel-Games/susuki"
license: "MIT"
stars: 258
language: "Rust"
created: "2026-12-13"
updated: "2026-12-22"
forks: 22
open_issues: 2
commits_30d: 92
commit_cadence: "daily"
commits_90d: 92
size_kb: 296842
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとプロトタイプで、動作確認環境はデスクトップGPU 1台とWindows上のChrome・Edgeです。対応自然言語はREADMEで確認できず不明です。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135420112140488742"]
fetched_at: "2026-12-23T05:31:27.571088+00:00"
---

# Susuki

## 出来ること

- 公式READMEによると、SusukiはWebGPUでピクセルアートゲームを描画するRust製エンジンです。ブラウザーとデスクトップで同じコードを実行でき、カメラ、照明、天候、衝突、JSON形式のレベル、UI、入力、サウンドなどを備えます。スターターゲームや機能サンプルも同梱されています。

## 目的・背景

- READMEは、アート、レベル、ゲームをコードとテキストファイルで扱い、コーディングエージェントが作業しやすいエンジンとして説明しています。エディターをクリックして操作する代わりに、コマンドラインからスクリーンショット、動画、音声、合否テストを実行できるとしています。

## 依存関係

- READMEにある実行手順ではRustツールチェーンとCargoを使います。ブラウザー向けビルドにはNode.js、wasm32-unknown-unknownターゲット、Cargo.lock記載版のwasm-bindgen-cliが必要です。WebGPU対応ブラウザーが必要と記載されています。

## 実行条件

- READMEではプロトタイプとされ、デスクトップGPU 1台、およびWindows上のChromeとEdgeでテストしたと記載されています。ブラウザー実行にはWebGPU対応ブラウザーが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例: `git clone --filter=blob:none --no-checkout https://github.com/Baylel-Games/susuki`、`cd susuki`、`git sparse-checkout set --no-cone '*' '!examples/viraj/**'`、`git checkout main`。Rust環境を用意した後、`cargo run --release --example field` でFieldのスターターゲームを起動できます。ブラウザー向けビルドは `rustup target add wasm32-unknown-unknown`、`cargo install wasm-bindgen-cli`（Cargo.lock記載版）、`node tools/build-web.js` の順です。

## 変更履歴

- 2026-12-23: 初回登録

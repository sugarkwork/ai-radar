---
name: "Automerge"
genre: "other"
url: "https://github.com/automerge/automerge"
repo: "automerge/automerge"
license: "MIT"
stars: 6810
language: "Rust"
created: "2019-12-26"
updated: "2026-12-21"
forks: 290
open_issues: 154
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 139264
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135775188335599953"]
fetched_at: "2026-12-24T05:10:36.675743+00:00"
---

# Automerge

## 出来ること

- 複数のCRDT実装、CRDT向けの圧縮形式、変更をネットワーク経由で効率よく送る同期プロトコルを提供します。READMEでは、ローカルファーストアプリの永続化を支援することを目的としています。

## 目的・背景

- 分散コンピューティングの難しさをアプリ開発者が意識せずに済むよう、リレーショナルデータベースがサーバーアプリを支えるのと同様の仕組みをローカルファーストアプリ向けに提供することを目指しています。READMEはAutomerge 3でメモリ使用量を約10分の1に削減したと述べています。これはプロジェクト側の報告で、独立した実測ではありません。

## 依存関係

- ビルドにはRustとNode.jsが必要です。Cライブラリのビルドにはcmake、cmocka、doxygen、ninjaも必要です。READMEでは、wasm-bindgen-cli、wasm-opt、cargo-denyのインストールと、Rustのwasm32-unknown-unknownターゲット追加も案内しています。

## 実行条件

- JavaScript向けには@automerge/automergeの安定版があり、RustコアはWebAssembly経由でJavaScriptに公開されています。Cライブラリはrust/automerge-cにあります。Rust APIは低レベルで文書化が不十分とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS向けREADME手順では、RustとHomebrewを導入し、`brew install cmake node cmocka`、`npm --prefix ./javascript install`、`cargo install wasm-bindgen-cli wasm-opt cargo-deny`を実行します。続けてnightly Rustとrust-src、wasm32-unknown-unknownターゲットを追加し、`./scripts/ci/run`を実行します。READMEはこの手順がmacOS 13.1（arm64）で2022年11月29日時点に動作したと記しています。

## 変更履歴

- 2026-12-24: 初回登録

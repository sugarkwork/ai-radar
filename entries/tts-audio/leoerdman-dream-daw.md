---
name: "Dream DAW"
genre: "tts-audio"
url: "https://github.com/leoerdman/Dream-DAW"
flags: ["unverified"]
risk_notes: "投稿にあるOpenRouter連携、AIによる編集、Demucsの利用条件は添付READMEでは確認できない。対応OSも明記されていない。"
repo: "leoerdman/Dream-DAW"
stars: 13
forks: 0
open_issues: 0
size_kb: 574876
language: "Rust"
created: "2026-02-11"
updated: "2026-11-25"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123393353509401039"]
fetched_at: "2026-12-25T02:13:08.887240+00:00"
---

# Dream DAW

## 出来ること

- READMEによると、音声の録音・オフライン書き出し、ミキサー、クリップ管理、オートメーション、Abletonプロジェクトのインポートを備える。VST2、VST3、Audio Unitを別プロセスでホストする構成。

## 目的・背景

- Rustの音声エンジンとReact/TypeScriptの画面を組み合わせたデスクトップDAW。Rustの型を基準にTypeScriptの型を生成し、リアルタイム処理には事前確保したキューとRCUによる状態切り替えを使う設計。

## 依存関係

- Rust 1.93.1、rustfmt、clippy、Node 22、pnpm 10。画面はReact 19、TypeScript、Vite、Tauriを使用。

## 実行条件

- READMEはワークスペースのテストとUIのビルド手順を示す。アプリ本体の起動手順や対応OSは記載されていない。MITライセンスは同梱・表示される第三者の音声素材、プリセット、フォント、プラグインバイナリには適用されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のツールを用意し、リポジトリのルートで `cargo fmt --check`、`cargo test --workspace --release` を実行する。UIは `pnpm -C frontend/ui_app install --frozen-lockfile`、`pnpm -C frontend/ui_app run sync:bindings`、`pnpm -C frontend/ui_app run build` の順に実行する。

## 変更履歴

- 2026-12-25: 初回登録

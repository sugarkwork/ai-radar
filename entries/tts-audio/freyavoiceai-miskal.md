---
name: "miskal"
genre: "tts-audio"
url: "https://github.com/freyavoiceai/miskal"
repo: "freyavoiceai/miskal"
stars: 18
forks: 3
open_issues: 1
size_kb: 237
language: "Rust"
created: "2026-12-16"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 18
commits_90d: 18
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2133398286035763496"]
fetched_at: "2026-12-25T08:07:16.365967+00:00"
---

# miskal

## 出来ること

- Rust製のCPU音声認識ランタイム。WAVの文字起こし、JSONLによる一括処理、速度・メモリ測定、C API経由の音声認識を提供する。READMEによると実行時にPython、PyTorch、ONNXは不要。

## 目的・背景

- 小型音声認識モデルをCPUで実行するための実装。作者はストリーミング音声入力、量子化重み、CPU命令セット別カーネルを説明している。速度・メモリ・認識精度の数値は作者の報告で、CPU、モデル、スレッド数、デコーダ設定に依存する。

## 依存関係

- ソースビルドにはCargoを使用する。CLIには音響モデルとSentencePieceモデルが必要。英語の言語モデル付き設定では別途.tlmを指定する。Pythonパッケージ経由の利用では初回にモデルを取得するとREADMEに記載されている。

## 実行条件

- README記載の配布バイナリはglibc 2.34以降を要求する。標準ビルドはx86-64-v3（AVX2とFMA）。AVX2非対応CPU向けにはtarget-cpu=x86-64でのビルド手順がある。64ビットARM向けのカーネルも記載されている。入力はPCM 8/16/24/32-bitまたはfloatのWAVで、モノラル化と16 kHzへの再サンプリングを行う。

対応言語: 音声認識モデルとして英語とトルコ語を掲載。（出典: https://github.com/freyavoiceai/miskal）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonパッケージの場合は `pip install miskal`、続いて `miskal run speech.wav`。ソースからは `cargo build --release` を実行し、モデルを用意して `lct transcribe miskal-en.fry spm-en-1024-v1.model a.wav` を使用する。READMEには `cargo test --release` と `lct bench MODEL.fry a.wav --repeat 3` も記載されている。

## 変更履歴

- 2026-12-25: 初回登録

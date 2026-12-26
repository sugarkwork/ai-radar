---
name: "Carillon"
genre: "model-serving"
url: "https://github.com/lucapersichini/carillon"
flags: ["unverified"]
risk_notes: "README記載の実機評価は16台のクラウドマシンで行われ、物理的なオフィスPCでは未検証です。実モデルはWindowsで未実行。READMEは「What each PC needs」節の途中で終わっており、後続情報は確認できません。"
repo: "lucapersichini/carillon"
stars: 24
forks: 2
open_issues: 0
size_kb: 14070
language: "Rust"
created: "2026-12-10"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132748559220986198"]
fetched_at: "2026-12-26T10:29:27.942149+00:00"
---

# Carillon

## 出来ること

- 通常のCPU搭載PCをネットワークでリング状に連携し、Qwen3.6-35B-A3Bを実行します。リング構成の管理、チャットインターフェース、OpenAI互換インターフェース経由のコーディングエージェントを備えます。READMEでは、現時点で動作するモデルはQwen3.6-35B-A3Bと説明されています。

## 目的・背景

- 単体のPCにモデル全体を載せられない場合に、複数の一般的なPCへMoEモデルを分散する研究プロトタイプです。READMEの実測は16台のレンタルマシンとエミュレートした1 Gbit/sネットワークで行われています。物理的なオフィスPCでの評価は未実施です。

## 依存関係

- READMEにあるビルド手順は、リポジトリ指定のRustツールチェーンを使用します。実モデルの実行にはQwen3.6-35B-A3Bのチェックポイント（約70 GB）、そこから作成するノード用ファイル、2・4・8・16台のPCリングが必要です。

## 実行条件

- WindowsまたはLinuxのx86-64を対象としています。実モデルのリング実行はLinuxで確認され、Windowsでは開発・テストやスタンドインノードの実行が記載されていますが、実モデルは未実行です。macOSのARM CPUは未試行です。まずは `cargo build --workspace --locked` でビルドし、README記載の `cargo run -p mesh-cli -- run-local --experts 32 --top-k 2 --hidden-size 256 --seed 42` でCPU上の合成MoEレイヤーを動かせます。このコマンドは言語モデルを読み込みません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ指定のRustツールチェーンを用意し、`cargo build --workspace --locked` を実行します。合成MoEレイヤーの確認には `cargo run -p mesh-cli -- run-local --experts 32 --top-k 2 --hidden-size 256 --seed 42` を実行します。実モデルを使う場合はチェックポイントとノード用ファイルを準備し、READMEが案内するADR 0103とロードマップの手順を参照してください。

## 変更履歴

- 2026-12-26: 初回登録

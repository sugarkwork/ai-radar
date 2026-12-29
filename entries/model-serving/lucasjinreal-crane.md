---
name: "Crane"
genre: "model-serving"
url: "https://github.com/lucasjinreal/Crane"
flags: ["unverified"]
risk_notes: "添付READMEの取得範囲では、具体的なビルド・CLI実行手順、必要なツールやハードウェアの詳細を確認できない。モデルごとの利用条件と対応自然言語も不明。"
repo: "lucasjinreal/Crane"
stars: 554
forks: 65
open_issues: 47
size_kb: 20007
language: "Rust"
created: "2025-03-19"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 34
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/ai_hakase_/status/2138040876693668038"]
fetched_at: "2026-12-29T23:28:44.314566+00:00"
---

# Crane

## 出来ること

- READMEによると、LLMや画像言語モデルとのチャット、OCR、音声合成・音声認識などに対応する推論フレームワーク。対応モデルにはQwen 3.5、Qwen3-VL、Qwen3-TTSなどが挙げられている。OpenAI互換APIとSGLangインターフェースも記載されている。

## 目的・背景

- RustのCandleを使い、カーネルによるLLM推論の高速化と、CPU・GPU上での実行を目指すプロジェクト。速度に関するREADMEの主張は独立に検証していない。

## 依存関係

- READMEはRustのCandleを利用すると説明している。取得範囲だけではビルドに必要な依存関係の全体を確認できない。

## 実行条件

- READMEはCPU、NVIDIA CUDA、macOSのMetalでの実行を説明している。対応バックエンドはモデルによって異なり、必要なメモリや具体的なOS・ツールの要件は取得範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリのREADMEで利用したいモデルと実行環境を確認し、該当するCLIまたはサーバーの手順を参照する。添付されたREADMEの範囲には具体的な実行コマンドが含まれていない。

## 変更履歴

- 2026-12-29: 初回登録

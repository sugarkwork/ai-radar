---
name: "OpenSenseNova/llama.cpp"
genre: "model-serving"
url: "https://github.com/OpenSenseNova/llama.cpp"
flags: ["unverified"]
risk_notes: "READMEにはSenseNova-Loop-9B固有の対応状況やmHCの実装説明がない。対象モデルの動作は未確認。"
repo: "OpenSenseNova/llama.cpp"
stars: 4
forks: 8
open_issues: 0
size_kb: 426145
language: "unknown"
created: "2026-11-18"
updated: "2026-11-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123402409368056145"]
fetched_at: "2026-12-25T04:07:25.708086+00:00"
---

# OpenSenseNova/llama.cpp

## 出来ること

- READMEによると、LLM・マルチモーダルモデルの推論をCLIまたはOpenAI互換APIサーバーで実行できる。Hugging Faceのモデルを指定する起動例がある。

## 目的・背景

- ggmlを基盤に、ローカルやクラウドの幅広いハードウェアでLLM推論を行うことを目標とするC/C++プロジェクト。

## 依存関係

- READMEはggmlを基盤ライブラリとして挙げている。ビルド要件の詳細はdocs/build.mdに案内されている。

## 実行条件

- READMEにはDocker、配布済みバイナリ、ソースビルドの選択肢がある。SenseNova固有の必要メモリやGPU条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのインストール手順に従い、CLIまたはサーバーを起動する。掲載例は `llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF` と `llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF`。例示モデルはSenseNovaではない。

## 変更履歴

- 2026-12-25: 初回登録

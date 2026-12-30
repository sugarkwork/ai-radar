---
name: "Extensa"
genre: "model-serving"
url: "https://github.com/dialectmaterial/extensa"
repo: "dialectmaterial/extensa"
license: "Apache-2.0"
stars: 427
language: "C++"
created: "2026-12-04"
updated: "2026-12-30"
forks: 52
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12842
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値は作者によるv0.8.0の特定環境での報告で、独立実測ではありません。実用性能や再現性は未確認です。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138121405170356723"]
fetched_at: "2026-12-30T15:46:24.722952+00:00"
---

# Extensa

## 出来ること

- READMEによると、ExtensaはHugging Faceのraw safetensorsからQwen4-35B-A3Bを実行し、OpenAI、Anthropic、Gemini API互換のローカルサーバーを提供します。Pi、Oh My Pi、Claude Code、Codex CLI、OpenCode向けのセットアップ補助も含まれます。

## 目的・背景

- 大きなモデルを8 GB VRAMのGPUでも動作させることを目指す推論サーバーとして説明されています。README掲載の速度や精度の数値は作者による特定構成での報告です。

## 依存関係

- README記載のLinuxビルド依存はC++20対応g++、Ninja、CUDA、liburing、PCRE2です。configure.pyの実行にはPython 3が必要です。実行時はNVIDIA GPU、CUDAランタイムとcuBLAS等が必要とされています。

## 実行条件

- READMEはNVIDIA GPUでVRAM 8 GB以上、x86_64 CPUでAVX2・FMA・F16C対応を要件として挙げています。ビルド済みLinux版はGPU世代ごとのCUDAアーキテクチャ、ドライバー、glibc要件が異なります。WindowsはネイティブMSVCビルド手順が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソースビルド例は、`git clone https://github.com/dialectmaterial/extensa.git && cd extensa`、`python3 configure.py --models=qwen4_moe`、`ninja`です。続いてHugging Face CLIでREADME記載のモデル重みを取得し、`./build/extensa serve ~/.local/share/extensa/base --dflash ~/.local/share/extensa/dflash2 --ctx 131072 --idle-sleep 300`でサーバーを起動します。エージェント接続設定には`setup`コマンドを使えます。

## 変更履歴

- 2026-12-30: 初回登録

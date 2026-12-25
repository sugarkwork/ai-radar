---
name: "vllm-fitq-a100"
genre: "model-serving"
url: "https://github.com/circuitbreaker77/vllm-fitq-a100"
repo: "circuitbreaker77/vllm-fitq-a100"
license: "Apache-2.0"
stars: 1
language: "Python"
created: "2026-12-23"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 23
commit_cadence: "daily"
commits_90d: 23
size_kb: 571
archived: false
flags: ["unverified"]
risk_notes: "速度・精度の数値はREADME記載の作者側測定で、独立検証ではない。READMEはFITQ 2.0対応を進行中とし、記載モデルでのテスト済みと説明している。vLLM内部APIを使う部分があり、記載以外の版では変更が必要な場合がある。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136335636718112804"]
fetched_at: "2026-12-25T20:46:33.340820+00:00"
---

# vllm-fitq-a100

## 出来ること

- FITQ 1.0の単一`.fitq`ファイルとFITQ 2.0の`safetensors`群＋`fitq_manifest.json`を、vLLM起動時に`--quantization fitq --load-format fitq`で読み込むプラグイン。READMEによるとvLLM本体のモデルコード、drafting、tool calls、image inputを維持する。A100向けCUDAカーネルを提供し、複数GPUはレイヤー単位のpipeline parallelに対応する。

## 目的・背景

- READMEは、vLLMがFITQ形式を直接読めないため、このプラグインで未改変のvLLMからFITQ量子化モデルを扱えるようにすると説明している。速度表はA100 80GB PCIe、単一リクエスト、温度0などの条件での作者側測定。行ごとにGPU枚数・電力上限・draft方式が異なるため、数値の比較では条件確認が必要。READMEは2026-12-25にHy4 Flashのdraft使用時の旧速度値にバグがあったと訂正し、修正後の再測定値は未掲載としている。

## 依存関係

- READMEに記載された依存・ビルド要件は、Linux、対象モデルに対応するvLLM、PyTorchのCUDA版に対応する`nvcc`、vLLMが受け入れるC++コンパイラ。開発環境としてvLLM nightly `0.36.0rc1.dev870+gfbad252b9`、PyTorch 2.14、CUDA 13.2、GCC 11を記載。Hy4.1 Flashには2026-12-24以降のnightlyが必要とされる。

## 実行条件

- NVIDIA A100（compute capability 8.0）。READMEではA100 80GB PCIeのみでテストしたと記載。Linuxと、対象モデルに対応するvLLM版が必要。bf16のみ対応。複数GPU分割は`--pipeline-parallel-size`に対応し、`--tensor-parallel-size`には非対応。FITQ 2.0はactivation block 128のみで、追加機能を要求するファイルやpartial/trimmedファイルには非対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- vLLMを入れたPython環境でリポジトリをcloneし、`CUDA_HOME=/path/to/cuda python kernels/build.py`、`pip install --no-deps -e .`を実行。起動例は`vllm serve MODEL_DIR --quantization fitq --load-format fitq --dtype bfloat16`。`MODEL_DIR`にはモデル形式に応じたFITQファイルまたはmanifestとsafetensors群に加え、モデルのconfig・tokenizerファイルが必要。モデル別のdrafter・parser設定はREADMEリンク先の`docs/running.md`を参照するよう案内されている。

## 変更履歴

- 2026-12-25: 初回登録

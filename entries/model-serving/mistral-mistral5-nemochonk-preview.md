---
name: "Mistral 5 — NemoChonk Preview on vLLM"
genre: "model-serving"
url: "https://github.com/mistral/Mistral5-NemoChonk-Preview"
repo: "mistral/Mistral5-NemoChonk-Preview"
stars: 67
forks: 25
open_issues: 32
size_kb: 61337
language: "Python"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134503568191140026"]
fetched_at: "2026-12-21T09:49:06.516489+00:00"
---

# Mistral 5 — NemoChonk Preview on vLLM

## 出来ること

- Mistral 5 NanoとFlashをOpenAI互換APIで提供するvLLM派生実装。READMEによると、MXFP4、3トークンのMTP、画像入力、推論強度設定、関数呼び出しに対応する。

## 目的・背景

- Mistralがモデル実装と量子化・疎注意カーネルをまとめた参照実装。READMEでは最高性能を追求した実装としての性能保証は示していない。BlackwellではFlashInfer CuTe-DSLとFlashMLA、HopperではHummingとTritonなどを使用すると説明されている。

## 依存関係

- Python >=3.11, <3.15、CUDA 13.x、PyTorch 2.14.0、FlashInfer 0.7.6.post1、mistral-common >=2.0.0rc1。SM100 FlashMLAにはCUDA >=12.8が必要。ソースビルドではrequirements/build/cuda.txt記載のビルド依存関係を使用する。

## 実行条件

- READMEの対象はBlackwell SM100/SM103とHopper SM90。Nanoは1 GPU、FlashはBlackwell 2枚以上（4枚推奨）、H200は4枚、H100は8枚と記載。MXFP4チェックポイントはNano約58 GiB、Flash約241 GiB。Linux系シェル向けの手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのHopper向け事前コンパイル版手順。
```bash
git clone https://github.com/mistral/Mistral5-NemoChonk-Preview.git
cd Mistral5-NemoChonk-Preview
pip install 'setuptools>=78.1.1,<81.0.0' 'setuptools-rust>=1.9.0,<1.14'
VLLM_USE_PRECOMPILED=1 \
VLLM_PRECOMPILED_WHEEL_COMMIT=5443de9e975463966b139b7d0432f074b3f0cfc2 \
  pip install -e '.[runai]' --no-build-isolation
```
別途用意したNanoチェックポイントを指定して起動する。
```bash
vllm serve ./mistral-5-nano-mxfp4 \
  --tokenizer-mode mistral --config-format mistral --load-format mistral \
  --speculative-config '{"method": "mtp", "num_speculative_tokens": 3}' \
  --reasoning-parser mistral --tool-call-parser mistral \
  --enable-auto-tool-choice --max-model-len 1048576
```
Blackwellの最適化済みSM100カーネルを使う場合はREADMEのソースビルド手順を使用し、起動ログで `SPARSE_MQA runs vLLM's FlashMLA kernels on SM100.` を確認する。

## 変更履歴

- 2026-12-22: 初回登録

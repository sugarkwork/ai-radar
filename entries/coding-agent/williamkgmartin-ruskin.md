---
name: "Ruskin"
genre: "coding-agent"
url: "https://github.com/williamkgmartin/ruskin"
repo: "williamkgmartin/ruskin"
license: "MIT"
stars: 7
language: "Python"
created: "2026-12-05"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 54
commit_cadence: "daily"
commits_90d: 54
size_kb: 2034
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順の実機動作、性能、再現性は独立に確認していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2135869428541821330"]
fetched_at: "2026-12-24T02:23:07.040737+00:00"
---

# Ruskin

## 出来ること

- READMEは、GGUF形式のMixture-of-Expertsモデルを対象とするQLoRAトレーナーと説明している。学習データとしてJSONL、Parquet、`hf:<dataset>`を受け付け、標準的なチャット・instruction形式を正規化すると記載。学習完了時には`adapter.safetensors`を保存し、GGUF LoRAアダプターを自動出力するとしている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEによると、量子化したベースモデルの重みを保持したまま、LoRAアダプターを学習することを目的とする。GPU・メモリ・PCIe・ディスク速度をベンチマークし、エキスパートの配置などを自動調整する機能も説明されている。効果や性能はREADME記載の主張で、独立実測ではない。

## 依存関係

- READMEのQuickstart記載ではLinuxまたはWSL2、Python 3.11以降、NVIDIA GPU（Turing `sm_75`からBlackwell `sm_120`、VRAM 6–8 GB以上）、PyTorch 2.14以降、Triton 3.8以降、Transformers 5.18以降が必要。`gcc`とLinux kernel headersがあるとネイティブの`io_uring`・`pread`ヘルパーを利用し、ない場合はPythonフォールバックがあるとしている。

## 実行条件

- READMEではLinuxまたはWSL2を前提としている。CUDA 12.xドライバー環境ではPyPI既定のPyTorch wheelとの不整合を避けるため、先に`torch==2.14.1+cu126`を入れる手順が案内されている。WSL2ではホストRAM上限の調整やGGUFファイルをLinuxファイルシステムに置く方法も記載。環境ごとの動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：1) `pip install ruskin`で導入。2) `ruskin doctor`でGPU等を確認し、`ruskin bench`でベンチマーク。3) 会話またはinstruction形式のJSONL等を準備。4) `ruskin train --model unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS --data my_data.jsonl --preset standard --epochs 1 --out runs/qwen4_sft`を実行。5) 学習後、`ruskin sample runs/qwen4_sft "Explain Mixture-of-Experts routing in two sentences." --compare`でサンプルを比較する。これはREADMEに掲載された例で、実行・再現性は未確認。

## 変更履歴

- 2026-12-24: 初回登録

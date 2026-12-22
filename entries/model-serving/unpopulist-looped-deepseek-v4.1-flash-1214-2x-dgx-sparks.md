---
name: "Looped DeepSeek-V4.1-Flash-1214 EXL3 on 2x DGX Sparks"
genre: "model-serving"
url: "https://github.com/unpopulist/Looped-DeepSeek-v4.1-Flash-1214-2x-DGX-Sparks"
flags: ["unverified"]
risk_notes: "性能値は作者の測定報告。LiveCodeBenchの改善は33件中1件であり、一般的な推論能力の向上は未確認。"
repo: "unpopulist/Looped-DeepSeek-v4.1-Flash-1214-2x-DGX-Sparks"
stars: 0
forks: 0
open_issues: 0
size_kb: 5624
language: "Python"
created: "2026-12-18"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 82
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/unpopulist/status/2134473310964523289"]
fetched_at: "2026-12-21T11:14:06.806965+00:00"
---

# Looped DeepSeek-V4.1-Flash-1214 EXL3 on 2x DGX Sparks

## 出来ること

- DeepSeek-V4.1-Flash-1214を2台のDGX Sparkで配信する。LoopLoRAによる中間層の反復と、推論effortに応じた反復の切り替えを提供する。READMEではOpenAI互換APIとAnthropic Messages、ツール呼び出し、画像・動画入力を説明している。

## 目的・背景

- 高いeffortの要求で中間層を3回通し、低いeffortでは通常の1回に戻す構成。作者の報告ではLiveCodeBench v6で29/33から30/33に改善し、高effortの単一ストリーム速度は約65.5 tok/s、低effortでは約102–112 tok/sだった。測定は指定の2台構成による。

## 依存関係

- README記載の構成はTensorFold、Zig 0.17.0、CUDA/Zigパッチ、LoopLoRAアダプター。アダプターはREADME指定のHugging Face配布先から取得する。

## 実行条件

- 2台のNVIDIA DGX Spark（GB10、各128 GB統合メモリ）とデュアルレール200 GbE RoCEv2接続を想定。READMEは最大1,048,576トークンのコンテキストと4並列ストリームを説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。
```bash
git clone https://github.com/unpopulist/Looped-DeepSeek-v4.1-Flash-1214-2x-DGX-Sparks.git
cd Looped-DeepSeek-v4.1-Flash-1214-2x-DGX-Sparks
mkdir -p ./adapters
curl -fL https://huggingface.co/unpopulist/DS4.1-Flash-1214-LoopLoRA/resolve/main/v41-1214-step000060.tar.gz | tar -xzf - -C ./adapters
./scripts/prepare.sh
POOL_TOKENS=1048576 LOOP_DIR="$(pwd)/adapters/v41-1214-step000060" LOOP_PASSES=3 LOOP_MODE=effort LOOP_CD_OMEGA=0.15 ./start.sh
```
停止には `./stop.sh` を使用する。

## 変更履歴

- 2026-12-22: 初回登録

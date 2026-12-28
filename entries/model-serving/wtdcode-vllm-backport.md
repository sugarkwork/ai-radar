---
name: "vLLM Backport"
genre: "model-serving"
url: "https://github.com/wtdcode/vllm-backport"
repo: "wtdcode/vllm-backport"
license: "Apache-2.0"
stars: 398
language: "Python"
created: "2026-08-04"
updated: "2026-12-25"
forks: 65
open_issues: 53
commits_30d: 87
commit_cadence: "daily"
commits_90d: 100
size_kb: 254254
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2125199044230209834"]
fetched_at: "2026-12-28T02:49:49.604379+00:00"
---

# vLLM Backport

## 出来ること

- READMEでは、A6000、RTX 3090、A100などの旧世代GPUで複数のモデルを動かすことに重点を置いたvLLM forkと説明している。対応表にはDeepSeek、Qwen、GLMなどのモデルと量子化・KV cache構成が掲載され、RTX 4090を含むAda sm89向けDockerイメージも案内されている。これらはREADMEの対応状況の記載であり、独立した動作検証結果ではない。

## 目的・背景

- READMEによると、stock vLLMでは既定でAmpereカーネルを維持しておらず、一部モデルまたはKV cacheは記載のGPU構成でstock vLLM非対応。このforkは旧世代GPUでfrontier modelsを動かすことを目的としている。

## 依存関係

- READMEのDocker Compose例はGPU予約を設定し、vLLMコンテナとLMCacheを使用する。LMCacheが不要な場合は `--kv-transfer-config` とLMCacheサービスを削除できると記載。モデルごとの量子化、tensor parallelismなどの設定はREADMEのレシピを参照。

## 実行条件

- README記載のイメージはCUDA 13.0。ドライバー580以上ではそのまま実行、データセンターまたはプロ向けGPUでドライバー535/550/565/570/575を使う場合は `VLLM_ENABLE_CUDA_COMPATIBILITY=1` を追加する。コンシューマー向けRTX 30xx/40xxはドライバー580以上が必要と記載。イメージタグはsm80（A100）、sm86（A6000、RTX 30xx）、sm89（RTX 4090、L40S）向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、対象GPU用の `lazymio/vllm-backport` Dockerイメージを選び、Compose設定のモデル名とモデル固有の起動フラグを設定して `docker compose up -d` を実行する。READMEにはモデル別の `vllm serve` 設定例もある。

## 変更履歴

- 2026-12-28: 初回登録

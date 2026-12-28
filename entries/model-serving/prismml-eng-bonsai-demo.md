---
name: "Bonsai Demo（Bonsai 2.5 27B）"
genre: "model-serving"
url: "https://github.com/PrismML-Eng/Bonsai-demo"
flags: ["unverified"]
risk_notes: "投稿にある「8 GB GPUで実行可能」「24 GB GPUではQ4を選ぶべき」という推奨、およびSWE-bench Verifiedの数値は、添付READMEでは確認できない。READMEではsetup.shが通常約7.6 GBのPQ2_0、CUDA系GPUでは約6.4 GBのPTQ1_0を取得すると説明しており、投稿の5.9 GBという数値との対応はREADMEから確定できない。"
repo: "PrismML-Eng/Bonsai-demo"
stars: 3841
forks: 455
open_issues: 30
size_kb: 42177
language: "Python"
created: "2026-03-25"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 51
commits_90d: 92
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/neuronxwhite/status/2125436285909336574"]
fetched_at: "2026-12-28T11:43:41.582670+00:00"
---

# Bonsai Demo（Bonsai 2.5 27B）

## 出来ること

- Bonsai 2.5 27Bをローカルで起動し、チャット、画像入力、ツール呼び出しに利用できる。READMEはMac（Metal）、Linux/Windows（CUDA、Vulkan、ROCm）、CPUを実行先として挙げている。

## 目的・背景

- Bonsai 2.5 27Bは、このデモの既定モデルとして掲載されている。READMEは長時間のツール利用を伴う作業向けと説明しているが、その性能説明やベンチマーク値はプロジェクト側の記述であり、ここでは独立検証済みとは扱わない。

## 依存関係

- setup.shは実行環境に合うllama.cppバイナリとモデルを取得する。既定ではOpen WebUIとコードインタープリターもセットアップされ、不要ならBONSAI_OPENWEBUI=0およびBONSAI_CODE_INTERPRETER=0で省略できる。PQ2_0とPTQ1_0にはPrismMLのllama.cpp forkが必要とREADMEに記載されている。

## 実行条件

- READMEはMac（Metal）、Linux/Windows（CUDA、Vulkan、ROCm）、またはCPUでの実行を案内している。既定のPQ2_0モデル取得量は約7.6 GB、CUDA系GPU向けPTQ1_0は約6.4 GBと記載。GPUごとの必要VRAMや投稿記載の8 GB・24 GB別推奨は、添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは `git clone https://github.com/PrismML-Eng/Bonsai-demo.git`、`cd Bonsai-demo`、`./setup.sh` の順に実行し、その後 `./scripts/start_llama_server.sh` でサーバーを起動する。WindowsはREADME記載のPowerShell手順と `setup.ps1`、`start_llama_server.ps1` を使う。

## 変更履歴

- 2026-12-28: 初回登録

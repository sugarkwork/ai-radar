---
name: "Qwen4-35B-A3B on Radeon 880M (llama.cpp, Vulkan)"
genre: "model-serving"
url: "https://github.com/enruben/qwen4-vulkan-880m"
repo: "enruben/qwen4-vulkan-880m"
license: "MIT"
stars: 2
language: "Shell"
created: "2026-12-06"
updated: "2026-12-26"
forks: 0
open_issues: 1
commits_30d: 55
commit_cadence: "daily"
commits_90d: 55
size_kb: 10005
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2132220296018973117"]
fetched_at: "2026-12-26T23:07:06.100264+00:00"
---

# Qwen4-35B-A3B on Radeon 880M (llama.cpp, Vulkan)

## 出来ること

- READMEでは、llama.cppに30個のパッチを適用し、MTP speculative decoding、Vulkanカーネル最適化などを使って、Radeon 880M搭載機でQwen4-35B-A3B-GGUF（UD-Q4_K_XL）をローカル推論する構成を説明している。作者報告では、エージェント型コーディングの32K〜48Kコンテキストでコード生成のdecodeが2.2〜2.5倍、48Kでのツール結果後の初回トークン時間が14.6秒から7.9秒になった。

## 目的・背景

- AMD Ryzen AIノートPCのiGPUで、長いコンテキストを使うローカル推論を高速化し、メモリ使用量を抑えることが目的。READMEに記載された比較は作者による測定であり、独立した再測定ではない。

## 依存関係

- README記載のnormalモードはllama.cppをiGPUで実行する。experimentalなhybridモードではFastFlowLMによるNPU prefillも使い、XDNA 2 NPU（`/dev/accel/accel0`）、podman、追加42 GBのディスク容量、RAMに他の大きな利用がないことが必要とされている。

## 実行条件

- READMEの計測機はRyzen AI 9 365、Radeon 880M（RDNA 3.5、12 CUs）、64 GB DDR5-5600、Fedora 44、kernel 7.3、Mesa 26.2 RADV。性能プロファイルで電源接続し、他のGPU利用を止めて測定したと記載されている。作者は、長時間の連続処理でDDR5が約80°Cからスロットリングし、速度が最大約40%低下すると報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEによると、パッチはllama.cppの`a274a39`を基点に`patches/`へ変更ごとに分けている。比較ビルドはclean checkoutから`install.sh`のオプションを使って作成したと記載されている。READMEの提示範囲には具体的なコマンド列がないため、ここではコマンドを補っていない。

## 変更履歴

- 2026-12-26: 初回登録

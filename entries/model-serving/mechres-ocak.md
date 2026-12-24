---
name: "Ocak"
genre: "model-serving"
url: "https://github.com/Mechres/ocak"
repo: "Mechres/ocak"
license: "MIT"
stars: 129
language: "Rust"
created: "2026-11-26"
updated: "2026-12-24"
forks: 10
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5933
archived: false
flags: ["unverified"]
risk_notes: "速度・対応環境・モデル規模などの性能情報はREADMEの作者記載で、独立実測ではありません。投稿の76 tokens/s対36 tokens/sという比較条件・結果は、添付READMEからは確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2133787084867748335"]
fetched_at: "2026-12-24T10:42:35.385479+00:00"
---

# Ocak

## 出来ること

- GGUFモデルをGPU上で動かすRust製の推論エンジン兼APIサーバー。独自のVulkan computeカーネルを使い、任意のHIPバックエンドとx86-64 CPUフォールバックも提供するとREADMEに記載されています。OpenAI互換のchat、completions、embeddings、audio APIおよびAnthropic Messages APIに対応。READMEはQwen4-35B-A3BをRX 6700 XT 12 GBで動かす例も掲載しています。

## 目的・背景

- CUDA、ROCm、llama.cppをビルドまたは実行に必要とせず、GPU向けVulkanカーネルでローカルLLM推論を行うことをREADMEで掲げています。

## 依存関係

- READMEによるとVulkan経路はraw Vulkan（ash）を使用し、HIPバックエンドは任意です。CPUフォールバックはx86-64向けです。ビルド手順や追加依存関係の詳細は、提供されたREADME抜粋では確認できません。

## 実行条件

- READMEはLinuxおよびWindows 11上の複数GPUでの動作確認を記載しています。例としてRX 6700 XT 12 GB、RX 7600 XT 16 GB、RX 6900 XT 16 GB、Intel Iris Xe、RTX 3080 Ti、RTX 5060が挙げられています。対応GPUやモデル別の要件はバックエンドとモデルに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME抜粋にはインストールや起動の具体的なコマンドが含まれていないため、最短手順は確認できません。

## 変更履歴

- 2026-12-24: 初回登録

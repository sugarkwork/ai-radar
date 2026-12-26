---
name: "pixi-llm-recipes"
genre: "model-serving"
url: "https://github.com/crusaderky/pixi-llm-recipes"
repo: "crusaderky/pixi-llm-recipes"
license: "unknown"
stars: 31
language: "HTML"
created: "2026-05-28"
updated: "2026-12-25"
forks: 1
open_issues: 0
commits_30d: 38
commit_cadence: "daily"
commits_90d: 100
size_kb: 19283
archived: false
flags: ["unverified"]
risk_notes: "作者の環境はNVIDIA RTX 3090（24 GB VRAM）で、異なるGPUではモデル・コンテキスト長・量子化設定の調整が必要とREADMEに記載。Linux/WindowsのCUDA表ではソースビルド環境のWindows対応が示されていない。リポジトリのライセンスは取得済み情報では不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132748548487696775"]
fetched_at: "2026-12-26T12:10:02.252852+00:00"
---

# pixi-llm-recipes

## 出来ること

- Pixi管理の環境でローカルLLMを動かし、piコーディングエージェントから利用するための個人用設定を提供する。READMEにはllama.cppのCPU/CUDA/ROCm/Vulkan環境、StrataおよびProject Mayaによるモデルサーバーの導入・起動手順がある。StrataはOpenAI・Anthropic・Responses互換APIを提供するとREADMEに説明されている。

## 目的・背景

- 作者のRTX 3090（24 GB VRAM）環境に合わせてモデルサイズ、コンテキスト長、量子化を選んだ設定。別のGPUでは `models.ini` とモデルの調整が必要とREADMEに記載。

## 依存関係

- Pixi環境を使用し、READMEでは手動で個別コンポーネントを導入せず `pixi install` で環境を構成すると説明。ROCm環境はシステムにAMD ROCm 10を導入し、既定では `/opt/rocm/core-10.0` を参照する。

## 実行条件

- READMEの対応表ではLinux x64でCPU/CUDA/ROCm/Vulkan各環境、Linux ARMでCPU/Vulkan環境、Windows x64でllama.cppのバイナリCPU/Vulkan環境が示されている。CUDAソース環境はLinux x64のみ。作者はRTX 3090・24 GB VRAMで調整したと記載しており、他のGPUでの動作や必要性能は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxではPixiを導入し、リポジトリ内で `pixi r install`、`pixi r llamacpp-start` を実行してllama.cppサーバーを起動する。WindowsではREADME記載のPixi導入後、`pixi r llamacpp-start` を実行する。環境を指定する場合は `pixi r -e llamacpp-source-cuda llamacpp-start` のように指定する。これはREADME掲載の手順で、独立した実機検証はしていない。

## 変更履歴

- 2026-12-26: 初回登録

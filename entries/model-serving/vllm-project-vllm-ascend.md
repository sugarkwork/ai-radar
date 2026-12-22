---
name: "vLLM Ascend Plugin"
genre: "model-serving"
url: "https://github.com/vllm-project/vllm-ascend"
repo: "vllm-project/vllm-ascend"
license: "Apache-2.0"
stars: 3555
language: "Python"
created: "2025-01-29"
updated: "2026-12-21"
forks: 3114
open_issues: 5909
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 193879
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Future2030728/status/2134334907732361265"]
fetched_at: "2026-12-21T18:34:37.418116+00:00"
---

# vLLM Ascend Plugin

## 出来ること

- 公式READMEでは、Huawei Ascend NPU上でvLLMを動かすためのコミュニティ管理ハードウェアプラグインと説明されています。Transformer系、MoE、Embedding、マルチモーダルLLMなどのオープンソースモデルを実行できるとREADMEは述べ、詳細はSupport Matrixへ案内しています。

## 目的・背景

- vLLMのハードウェアプラグイン方式に沿い、Ascend NPUとの統合を分離することを目的としています。READMEはvLLMコミュニティにおけるAscendバックエンドの推奨方式と説明しています。

## 依存関係

- README記載の前提ソフトウェアはPython 3.12、CANN 9.2.1、PyTorch 2.13.0+cpu、TorchNPU 2.13.0.post1+dev20261216、およびvllm-ascendと同じバージョンのvLLMです。

## 実行条件

- README記載のハードウェアはAtlas 800I A2/A3シリーズ、Atlas 300I Duo、950PRおよび950DT製品、OSはLinuxです。利用開始はREADME掲載のQuickStartおよびInstallationを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはv0.30.0.post2を最新安定版として案内し、同版のQuickStartとInstallationへのリンクを掲載しています。ここではREADMEが案内する資料を参照する手順まで確認でき、実行・動作は未確認です。

## 変更履歴

- 2026-12-22: 初回登録

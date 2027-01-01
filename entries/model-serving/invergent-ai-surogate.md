---
name: "Surogate Engine"
genre: "model-serving"
url: "https://github.com/invergent-ai/surogate"
flags: ["unverified"]
risk_notes: "投稿にあるモデルの学習・後学習の詳細、35B中約3Bのアクティブ化、ネイティブ262Kコンテキストの主張は、添付READMEでは確認できない。READMEにはDGX SparkでのYaRN使用時の100万トークン文脈ベンチマークがあるが、投稿中のモデル仕様全体を裏付けるものではない。ベンチマークはリポジトリ記載の結果で、独立実測ではない。"
repo: "invergent-ai/surogate"
stars: 906
forks: 20
open_issues: 6
size_kb: 101781
language: "C++"
created: "2026-01-02"
updated: "2026-12-30"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126005564069367821"]
fetched_at: "2026-12-31T23:50:07.206726+00:00"
---

# Surogate Engine

## 出来ること

- 公式READMEによると、Surogate EngineはC++/CUDAベースのLLM学習・推論ツールキット。事前学習、LoRA/QLoRAによるファインチューニング、GRPO/DPO、蒸留、HTTP API経由のモデル配信を掲げている。READMEにはDGX Spark上でSurogate3.7-35B-A3BをNVFP4で動かした推論ベンチマークも掲載されている。

## 目的・背景

- 学習と推論を一つのツールキットにまとめ、NVIDIA GPU向けのネイティブエンジンで処理することをREADMEは目的として説明している。

## 依存関係

- READMEはC++/CUDAエンジンとNVIDIAハードウェアを示している。具体的なCUDA版、ドライバー、追加依存パッケージの要件は添付READMEから確認できない。

## 実行条件

- READMEには複数のNVIDIA GPU構成での測定例がある。DGX SparkではSurogate3.7-35B-A3BをNVFP4で測定し、8エージェント・100k〜200kコンテキストの結果と、YaRNによる100万トークン文脈の測定結果を掲載している。必要な最小ハードウェアやセットアップ条件は添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの範囲では、具体的なインストールおよび起動コマンドを確認できない。READMEはQuickstartとドキュメントへのリンクを案内している。

## 変更履歴

- 2027-01-01: 初回登録

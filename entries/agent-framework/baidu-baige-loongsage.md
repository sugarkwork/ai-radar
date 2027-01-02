---
name: "LoongSage"
genre: "agent-framework"
url: "https://github.com/baidu-baige/LoongSage"
repo: "baidu-baige/LoongSage"
license: "Apache-2.0"
stars: 2157
language: "Python"
created: "2026-08-28"
updated: "2026-12-25"
forks: 48
open_issues: 40
commits_30d: 36
commit_cadence: "daily"
commits_90d: 100
size_kb: 74795
archived: false
flags: ["unverified"]
risk_notes: "Performance, convergence, and production-hardening statements are claims made by the project authors; they are not independently verified here. The supplied README excerpt does not include the complete setup and execution instructions, so exact runtime requirements and a shortest reproducible setup procedure are not established."
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Ryrenz/status/2129911054662590970"]
fetched_at: "2027-01-02T10:47:11.997703+00:00"
---

# LoongSage

## 出来ること

- LLMの事後学習向け強化学習フレームワーク。AgentFlowによるエージェント接続と軌跡収集、PG/GKD系・混合オンライン蒸留、複数データソースの混合学習に対応するとREADMEに記載されています。Rayでスケジューリングし、Megatron-Coreを学習、SGLangを推論バックエンドとして利用します。

## 目的・背景

- 大規模LLM向けに、エージェント実装と学習基盤を分離し、学習と推論の整合性や大規模実行を扱うことを目的としていると作者は説明しています。

## 依存関係

- READMEが中核バックエンドとして挙げるものはRay、Megatron-Core、Megatron-Bridge、SGLangです。

## 実行条件

- READMEのバッジにはPython 3.12と記載があります。大規模モデルの学習を想定したGPU環境や具体的なハードウェア要件は、提供されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文には具体的なインストール・実行コマンドが含まれていないため、再現可能な最短手順は確認できません。

## 変更履歴

- 2027-01-02: 初回登録

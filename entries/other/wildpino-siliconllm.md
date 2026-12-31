---
name: "SiliconLLM"
genre: "other"
url: "https://github.com/WildPino/SiliconLLM"
repo: "WildPino/SiliconLLM"
license: "AGPL-3.0"
language: "C"
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された実験結果・性能値は作者の報告であり、独立実測ではない。"
stars: 18
forks: 0
open_issues: 0
size_kb: 548887
created: "2026-05-23"
updated: "2026-12-31"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ai_hakase_/status/2138627242460594230"]
fetched_at: "2026-12-31T16:10:41.120498+00:00"
---

# SiliconLLM

## 出来ること

- CPUでの実行を想定したLLMアーキテクチャを研究するリポジトリ。READMEでは、state-space層とsliding-window attention層からなる小さなcoreに、product-key routingで選ぶ小型expert群を組み合わせる設計を説明している。作者報告の実験では、expert bankの規模別に言語モデル指標、phone-book recall、CPU生成速度を比較している。

## 目的・背景

- READMEによると、CPUでは重みをRAMから読む時間が生成速度を左右するという前提から、GPUモデルを単に小型化するのでなく、CPUとシステムRAM向けに構成したアーキテクチャを検討している。組み合わせる要素としてMamba系SSM、product-key experts、ternary weightsを挙げている。

## 依存関係

- READMEに記載された実験説明ではPyTorch学習とC推論エンジンに言及している。導入に必要な依存パッケージ一式は、提供されたREADME本文から確認できない。

## 実行条件

- README記載の実験環境はRyzen 5 3600X（6 cores、AVX2、AVX-512なし）、80 GB DDR4、RTX 3060 12 GB。これは記載された実験の環境であり、一般的な最低要件はREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文には、リポジトリの導入・実行コマンドを含む最短手順の記載を確認できない。READMEは実験設計と結果の概要を示している。

## 変更履歴

- 2026-12-31: 初回登録

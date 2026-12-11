---
name: "深入理解 AI Infra：量化分析与系统设计"
genre: "other"
url: "https://github.com/bojieli/ai-infra-book"
repo: "bojieli/ai-infra-book"
license: "Apache-2.0"
stars: 8742
language: "Python"
created: "2026-08-22"
updated: "2026-12-04"
forks: 743
open_issues: 2
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 1910928
archived: false
flags: ["unverified"]
risk_notes: "书稿仍是初稿并持续修订。README 所述估算与实验结果未在本次审查中独立复现；使用时需核对书稿版本、模型、硬件及输入参数。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/Ryrenz/status/2121266858128978220"]
fetched_at: "2026-12-11T20:23:15.686706+00:00"
---

# 深入理解 AI Infra：量化分析与系统设计

## 出来ること

- AI Infra の量化分析とシステム設計を扱う書籍。README によれば、全12章でモデル構造、推論・訓練負荷、アクセラレータ、演算子・ランタイム、ネットワーク、推論最適化、分散推論、訓練システム、端・エッジ・クラウド連携を取り上げる。配套計算ツールでモデルと入力条件を指定し、資源需要を見積もれる。

## 目的・背景

- 著者は、モデルを使うアプリケーションの遅延やコストを理解するには、それを支えるインフラの制約を理解する必要があると説明している。本書は計算・メモリ・通信・依存関係をハードウェアの容量、帯域、演算性能と照らして設計を導くことを目的とする。これらはREADMEに記載された著者の説明であり、独立した効果測定ではない。

## 依存関係

- 静的な配套計算は Python 3.10 以降と標準ライブラリで実行でき、GPUとモデル重みは不要。実験によっては別途GPUや依存物が必要。リポジトリは論文や大きな入力・測定記録にGit LFSを使い、それらの合計は約20 GBとREADMEに記載されている。

## 実行条件

- 計算例はリポジトリをcloneし、`python3 calculations/calc.py models` で対応モデルを確認できる。Qwen3-8Bの8192-token prefillの推定は `python3 calculations/calc.py forward --model qwen3-8b --tokens 8192 --format md`。静的計算にGPU・モデル重みは不要。Git LFSの実験資料が必要な場合はGit LFSを導入して対象ディレクトリを取得する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/bojieli/ai-infra-book.git` と `cd ai-infra-book` を実行する。
2. `python3 calculations/calc.py models` でモデル一覧を確認する。
3. 例として `python3 calculations/calc.py forward --model qwen3-8b --tokens 8192 --format md` を実行し、推定結果を確認する。

## 変更履歴

- 2026-12-11: 初回登録

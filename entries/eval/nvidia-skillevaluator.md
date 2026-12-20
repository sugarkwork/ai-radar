---
name: "NVIDIA SkillEvaluator"
genre: "eval"
url: "https://github.com/NVIDIA/SkillEvaluator"
repo: "NVIDIA/SkillEvaluator"
license: "Apache-2.0"
stars: 5055
language: "Python"
created: "2026-06-24"
updated: "2026-12-19"
forks: 483
open_issues: 44
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 34634
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/RoundtableSpace/status/2122098569414926751"]
fetched_at: "2026-12-20T00:12:45.939643+00:00"
---

# NVIDIA SkillEvaluator

## 出来ること

- 公式READMEによると、AIエージェントのスキルやプラグインを検査し、品質・セキュリティ・互換性を評価できます。Tier 1には品質、スキーマ、バージョン、PII、ライセンス、Unicode、スクリプトのlint、Harness Checkなどが含まれます。Tier 3ではスキルあり・なしのエージェント実行を比較してタスク結果への影響を測ると説明されています。これらはREADMEの機能説明であり、独立した実行結果は確認していません。

## 目的・背景

- スキルの品質検査に加え、エージェントがスキルを読み込めるか、スキルがタスク結果にどう影響するかを評価するツールとしてREADMEで紹介されています。READMEはNVIDIA Verified Skills pipelineの一部と説明しています。

## 依存関係

- README記載のTier 1品質検査はAPIキー、スキャナー、GPU、Dockerなしで実行できるとされています。全Tierの例ではPython 3.12–3.14、追加依存関係、NVIDIA BuildのAPIキーを使い、Tier 3は既定でDockerを使用します。Tier 1のセキュリティ・コード整合性検査にはSkillSpector、Gitleaks、Bandit、任意のSemgrepなどが挙げられています。

## 実行条件

- READMEの基本例はPython 3.12–3.14環境で `pip install skillevaluator` を実行し、`skillevaluator validate ./my-skill --tiers 1` でTier 1を実行します。全Tierの例では適格なNVIDIA Developer Program会員がNVIDIA Buildに登録してAPIキーを取得し、スキャナーをセットアップしてDockerを起動したうえで、`python -m pip install "skillevaluator[all]>=1.4.0"`、`SKILL_EVAL_LLM_PROVIDER=nv_build`、`NVIDIA_API_KEY`を設定して実行します。NVIDIA Buildの利用は無料プロトタイピングとして説明され、アクセス条件とレート制限の対象です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Tier 1のみなら、Python 3.12–3.14環境に `pip install skillevaluator` でCLIを入れ、`skillevaluator validate ./my-skill --tiers 1` を実行します。品質スコアだけを確認する例として `skillevaluator quality-check ./my-skill` もREADMEに記載されています。すべてのTierを使う場合は追加セットアップとAPIキーが必要です。

## 変更履歴

- 2026-12-20: 初回登録

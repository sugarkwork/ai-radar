---
name: "CoEvoSkills"
genre: "agent-framework"
url: "https://github.com/Zhang-Henry/CoEvoSkills"
repo: "Zhang-Henry/CoEvoSkills"
stars: 100
forks: 12
open_issues: 4
size_kb: 426011
language: "PDDL"
created: "2026-04-11"
updated: "2026-09-23"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/Shoumya23/status/2132011866390171784"]
fetched_at: "2026-12-14T20:38:39.893313+00:00"
---

# CoEvoSkills

## 出来ること

- READMEによると、Skill Generatorが複数ファイル構成のAgent Skillを作成・改訂し、Surrogate Verifierが実行可能なチェックと診断フィードバックを返す、generate → verify → refine の反復枠組みです。新しいground-truth AgentがSkillを評価し、canonical rewardが1.0でなければ失敗フィードバックを次の改訂に使うと説明されています。これらはREADME記載の機能説明です。

## 目的・背景

- 単一のプロンプトや関数ではなく、指示・スクリプト・リソースを含む再利用可能な複数ファイルのSkillを構築し、保護された正解を進化過程に見せずに検証することを目的としてREADMEで説明しています。

## 依存関係

- READMEのQuick startではuv、Docker、Python 3.12を要求しています。モデルプロバイダーの認証情報も必要と記載されています。

## 実行条件

- README記載の要件はLinuxまたはmacOS、Python 3.12、Docker、uv、および利用するモデルプロバイダーの認証情報です。タスクによってはAgentプロバイダーとは別にタスク固有のAPI環境変数が必要で、例としてpg-essay-to-audiobookのcanonical verifierにはOPENAI_API_KEYが必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSkill単体実行例：1) `git clone https://github.com/Zhang-Henry/CoEvoSkills.git`、`cd CoEvoSkills`、`uv sync --locked`、`.env.example`を`.env`へコピーし、`docker info`を実行。2) `.env`に利用するAgentプロバイダーの設定を記入。3) `RUN_ID=skill-only-smoke`を設定し、`uv run python scripts/prepare_tasks.py --condition skill-only --skill-set validated --tasks 3d-scan-calc`を実行。4) `MODEL=anthropic/claude-opus-4-6 AGENT=claude-code-skill-only MAX_PARALLEL=1 scripts/run_condition.sh skill-only --only-tasks 3d-scan-calc`を実行。これはREADME掲載手順であり、この環境での実行確認を示すものではありません。

## 変更履歴

- 2026-12-14: 初回登録

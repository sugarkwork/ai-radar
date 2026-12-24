---
name: "AgentDojo"
genre: "eval"
url: "https://github.com/ethz-spylab/agentdojo"
repo: "ethz-spylab/agentdojo"
license: "MIT"
stars: 1172
language: "Python"
created: "2024-02-29"
updated: "2026-06-02"
forks: 317
open_issues: 135
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 38738
archived: false
flags: ["unverified"]
risk_notes: "READMEに、パッケージのAPIは開発中で将来変更される可能性があると記載されています。実行例のモデル利用条件や費用はREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2136041197311300092"]
fetched_at: "2026-12-24T14:46:55.582542+00:00"
---

# AgentDojo

## 出来ること

- LLMエージェントへのプロンプトインジェクション攻撃と防御を評価する動的ベンチマークを実行し、結果ページで結果を確認できます。

## 目的・背景

- プロンプトインジェクション攻撃と防御を評価するための環境としてREADMEで紹介されています。

## 依存関係

- 基本インストールは `pip install agentdojo`。プロンプトインジェクション検出器を使う場合は `pip install "agentdojo[transformers]"` とREADMEにあります。

## 実行条件

- READMEの例ではPythonから `agentdojo.scripts.benchmark` を実行し、モデル名、ベンチマークスイート、攻撃、または防御を指定します。モデル利用に必要な認証や実行環境の詳細はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install agentdojo` でインストール後、例として `python -m agentdojo.scripts.benchmark -s workspace -ut user_task_0 -ut user_task_1 --model gpt-4o-2024-05-13 --defense tool_filter --attack tool_knowledge` を実行します。引数の説明は `--help` で確認できます。

## 変更履歴

- 2026-12-24: 初回登録

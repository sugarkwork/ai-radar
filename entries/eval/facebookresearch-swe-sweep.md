---
name: "SWE-sweep"
genre: "eval"
url: "https://github.com/facebookresearch/swe-sweep"
flags: ["unverified"]
risk_notes: "ライセンスの種類は確認できていません。READMEはLICENSEファイルを参照していますが、そのライセンス条件自体は提示資料から確認できません。 GitHub APIでライセンスを確認できていません。"
repo: "facebookresearch/swe-sweep"
stars: 275
forks: 32
open_issues: 48
size_kb: 12810
language: "Python"
created: "2026-10-01"
updated: "2026-12-06"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 19
commit_cadence: "monthly"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/ai_hakase_/status/2121529198737002784"]
fetched_at: "2026-12-14T11:08:27.059122+00:00"
---

# SWE-sweep

## 出来ること

- 実リポジトリを対象に、エージェントがバグを見つけて修正した数を評価するベンチマークです。タスクごとの評価と、複数タスクの最終スコア集計を行えます。

## 目的・背景

- READMEは、エージェントにバグの種類や場所のヒントを与えず、大規模なコードベースでどれだけバグを発見・修正できるかを評価するものと説明しています。最終スコアは、各タスクの修正数を重みとするマイクロ平均と説明されています。

## 依存関係

- READMEによると、このリポジトリのコードはHarborを利用する薄いラッパーです。必要なHarborの機能に対応するため、Harborのソースリポジトリから互換性のあるリビジョンを固定しています。Python環境の管理にはuvを推奨し、uv syncまたはpip install .でインストールする手順が示されています。

## 実行条件

- READMEはCIのテスト対象Pythonバージョンとして3.12と3.13を挙げています。タスク評価にはタスク名と、そのタスクのベースコミットに対するunified diffを渡します。Harborはタスクの別個の検証環境で結果を評価し、既定ではjobs/以下に結果を書き出すと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のセットアップ手順：
1. `git clone https://github.com/facebookresearch/swe-sweep.git`
2. `cd swe-sweep`
3. `uv sync`（または `pip install .`）
4. `sweep infra doctor` でセットアップを確認

単一タスクを評価する場合は `sweep eval <task> <path/to/submission.diff>` を実行します。評価済み試行の集計例は `sweep info path/to/graded-solutions --per-task` と `sweep info path/to/graded-solutions --json` です。これらはREADMEに記載された手順であり、この登録では実行確認していません。

## 変更履歴

- 2026-12-14: 初回登録

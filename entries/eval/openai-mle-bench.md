---
name: "MLE-bench"
genre: "eval"
url: "https://github.com/openai/mle-bench"
repo: "openai/mle-bench"
license: "unknown"
stars: 1825
language: "Python"
created: "2024-10-08"
updated: "2026-12-09"
forks: 272
open_issues: 24
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 760
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、リーダーボードは公平性を確保する手順の改良中で、新規投稿を受け付けていません。README掲載の評価結果は記載内容として扱い、独立した再測定結果とはみなしません。ライセンスは提供された情報では確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134801973928919237"]
fetched_at: "2026-12-21T01:44:00.567715+00:00"
---

# MLE-bench

## 出来ること

- 機械学習エンジニアリング課題でエージェントを評価するためのデータセット構築コードと評価ロジックを公開しています。READMEには複雑度別のリーダーボードと追加投稿の結果が掲載されています。

## 目的・背景

- 論文「MLE-Bench: Evaluating Machine Learning Agents on Machine Learning Engineering」に基づくベンチマークです。READMEは、エージェントやLLMの評価結果にはばらつきがあるとして、複数seedでの評価と平均・標準誤差の報告を推奨しています。

## 依存関係

- READMEの集計例では `uv run` を使います。その他の依存関係は、提供されたREADMEの範囲からは確認できません。

## 実行条件

- READMEが推奨する比較条件は、各評価を少なくとも3 seedで繰り返すこと、実行時間24時間、36 vCPU・440GB RAM・24GB A10 GPUです。これらの計算資源は厳格な要件ではなく、推奨値として記載されています。軽量評価には、75競技中22競技からなるLow complexity splitを推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 採点レポートをrun groupごとに `runs/` に置き、`runs/run_group_experiments.csv` に実験IDを記載します。次に `uv run python experiments/aggregate_grading_reports.py --experiment-id <exp_id> --split low`、同じコマンドの `--split medium`、`--split high`、`--split split75` を実行します。各splitについて `any_medal_percentage` の平均と標準誤差を報告します。

## 変更履歴

- 2026-12-21: 初回登録

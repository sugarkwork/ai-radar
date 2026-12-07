---
name: "Auto-Empirical Research Skills (AERS)"
genre: "agent-framework"
url: "https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills"
repo: "brycewang-stanford/Auto-Empirical-Research-Skills"
license: "unknown"
stars: 5500
language: "Stata"
created: "2026-04-03"
updated: "2026-12-04"
forks: 610
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 46
size_kb: 74876
archived: false
flags: ["unverified"]
risk_notes: "READMEの概要は78合集・1,151 skillsとする一方、投稿は23,000以上のAgent技能とする。READMEの記載に従い、投稿の規模主張は確認済みの事実として扱わない。論文作成の品質、全工程の自動実行、実用性は独立検証していない。READMEはCC BY-SA 4.0バッジを掲示するが、配布物ごとのライセンス条件は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/ggboy16888/status/2129508650708308195"]
fetched_at: "2026-12-07T08:43:46.132838+00:00"
---

# Auto-Empirical Research Skills (AERS)

## 出来ること

- READMEによると、実証社会科学向けのAIエージェント技能集で、選題、文献レビュー、データ取得、識別戦略、推定、頑健性検査、表・図、論文執筆、査読対応、投稿などを扱う。概要では78合集・1,151 skillsと記載。READMEは旗艦ワークフローについて19件の数値ベンチマークと行動評価を挙げる一方、それらは必要条件であり十分条件ではなく、文章品質を認証せず研究設計全体も網羅しないと説明している。

## 目的・背景

- 実証社会科学研究の各段階で利用できるskillをまとめ、研究者が途中で介入・編集しながら進められるようにすることを目的とする。READMEは、Stanford REAP × StatsPAIチームが開発・保守すると記載。

## 依存関係

- README記載の手動プラグイン導入例は Claude Code v2.1以上を条件とする。個別skillの実行時依存関係はskillや利用する技術スタックにより異なり、ここに添付されたREADMEだけでは特定できない。

## 実行条件

- READMEはClaude Code、Codex等での利用を案内し、導入スコープとしてディレクトリ、プロジェクト、グローバルを説明する。例示のプラグイン市場方式はClaude Code v2.1以上。skillを自然言語タスクから選択させる方法と、方法・skill名を明示する方法が記載されている。個々のskillのOS対応や実行環境条件は一律には確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語READMEへのリンクは存在するが、添付されたREADME本文だけではskillの入出力における日本語対応を確認できない。（出典: https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills）

## 最短手順

- READMEのClaude Codeプラグイン導入例：`claude plugin marketplace add brycewang-stanford/Auto-Empirical-Research-Skills` を実行し、続けて目的に応じて `claude plugin install aer-skills@auto-empirical-research-skills`、`empirical-analysis-python@auto-empirical-research-skills`、`empirical-analysis-stata@auto-empirical-research-skills`、`empirical-analysis-r@auto-empirical-research-skills` のいずれかを導入する。新しい会話で研究タスクを自然言語で伝え、必要に応じて手法またはskill名を指定する。

## 変更履歴

- 2026-12-07: 初回登録

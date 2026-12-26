---
name: "ai-experiment-lab"
genre: "eval"
url: "https://github.com/arimoto1-beep/ai-experiment-lab"
repo: "arimoto1-beep/ai-experiment-lab"
license: "unknown"
stars: 0
language: "Python"
created: "2026-10-10"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16079
archived: false
flags: ["unverified"]
risk_notes: "投稿本文はClaude Haiku 5.5 / highを使った「第46回実験」と説明しているが、添付READMEで確認できる記事一覧の先頭は第32回で、この投稿の実験記録や手順はREADME内で確認できない。投稿に記載された実験内容は投稿者の説明として扱い、リポジトリ上の独立した裏付けとは区別する。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/arisan2026/status/2136622768426996013"]
fetched_at: "2026-12-26T03:57:38.006621+00:00"
---

# ai-experiment-lab

## 出来ること

- AIの能力・判断・協調・自律性を実験で検証するプロジェクト。READMEには、モデルや推論設定を変えた比較、回答の正誤・形式・実行時間・API換算費用の記録、コードレビュー実験、実験記録の公開例が記載されている。

## 目的・背景

- AIの能力や判断を実験で検証し、条件、結果、限界を記録する。READMEは各実験について、対象課題や試行数、結果、未判定の点を説明している。

## 依存関係

- READMEで確認できる範囲では、PythonとClaude Code CLIを使う実験例がある。個々の実験ツールの依存パッケージ一覧は確認できない。

## 実行条件

- README記載のHaiku 5.5 / Opus 4.8比較例では、Claude Code 2.1.293以上が必要とされ、PowerShellから `python -m ai_lab run` を使う手順が示されている。これは同比較環境の条件であり、リポジトリ全体の共通要件とは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの比較例では、まず `python -m ai_lab run --problem duration_parse --model haiku --effort medium --runs 3 --dry-run` のように `--dry-run` 付きで設定を確認する。READMEはdry-runではモデルを呼び出さないと説明している。実モデルを使う手順も別に掲載されているが、この確認では実行していない。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "Anthropic's Original Performance Take-Home"
genre: "eval"
url: "https://github.com/anthropics/original_performance_takehome"
repo: "anthropics/original_performance_takehome"
license: "unknown"
stars: 4261
language: "Python"
created: "2026-01-19"
updated: "2026-01-22"
forks: 951
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値は異なる実行時間やハーネスでの過去の結果として記載されており、このリポジトリの現行コードで独立に再測定した値ではない。ライセンスは添付READMEに記載がない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Ryrenz/status/2130371854992863427"]
fetched_at: "2026-12-29T01:08:18.971998+00:00"
---

# Anthropic's Original Performance Take-Home

## 出来ること

- シミュレーションマシン上で実行する課題コードを最適化し、`python tests/submission_tests.py` でサイクル数の閾値を確認できます。READMEには、過去のモデル実行で記録されたサイクル数も紹介されています。

## 目的・背景

- READMEによると、時間制限付き課題の旧版をベースに、スターターコードを最も遅いベースラインへ戻したリポジトリです。README記載のモデル性能値は、元の2時間版や異なる計算時間・ハーネスでの結果です。

## 依存関係

- READMEには依存パッケージの一覧や導入手順の記載がありません。

## 実行条件

- READMEに記載された検証コマンドは `python tests/submission_tests.py` です。Pythonの必要バージョンや追加の実行環境条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 課題コードを最適化し、`python tests/submission_tests.py` を実行して通過した閾値とサイクル数を確認します。提出時の検証では、READMEは `git diff origin/main tests/` が空であることの確認も案内しています。

## 変更履歴

- 2026-12-29: 初回登録

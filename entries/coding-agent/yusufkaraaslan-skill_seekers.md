---
name: "Skill Seekers"
genre: "coding-agent"
url: "https://github.com/yusufkaraaslan/Skill_Seekers"
repo: "yusufkaraaslan/Skill_Seekers"
license: "MIT"
stars: 15527
language: "Python"
created: "2025-10-17"
updated: "2026-12-16"
forks: 1606
open_issues: 52
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 28603
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と手順は独立した実機検証をしていないため、実用性と再現性は未確認です。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/awe0_io/status/2121901136496165040"]
fetched_at: "2026-12-18T12:33:02.596838+00:00"
---

# Skill Seekers

## 出来ること

- 公式READMEは、ドキュメント、リポジトリ、ファイルからAIエージェント向けの再利用可能なスキルを作成できると説明しています。`SKILL.md`を入口に、関連する例・API情報・ソース資料を参照する構成です。READMEには、複数ソースの組み合わせ、ローカルファイルの利用、検索用インデックスの作成、複数エージェント向けのインストール方法も記載されています。

## 目的・背景

- スキルを一度作成し、ローカルで編集したり、プロジェクトにインストールしたり、検索用に出力したりする用途をREADMEが示しています。

## 依存関係

- UI付きパッケージのインストール例は `python -m pip install "skill-seekers[ui]"`。ソースから最新コードを使う手順ではGitとNode.js 22.12以降を使い、UIの依存関係を `npm --prefix ui ci` で導入します。

## 実行条件

- READMEのクイックスタートはPython 3.10以降と仮想環境を指定しています。CLIのみの場合は `python -m pip install skill-seekers`、UIを使う場合は `python -m pip install "skill-seekers[ui]"` の後に `skill-seekers ui` を実行します。ソースからUIを起動する手順にはGitとNode.js 22.12以降が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例では、CLIを `python -m pip install skill-seekers` でインストールし、`skill-seekers create https://docs.djangoproject.com/ --name django --max-pages 10 --enhance-level 0` でスキルを作成します。続けて `skill-seekers package output/django --target claude` でパッケージ化します。READMEは生成された `output/django/SKILL.md` を確認する手順も示しています。

## 変更履歴

- 2026-12-18: 初回登録

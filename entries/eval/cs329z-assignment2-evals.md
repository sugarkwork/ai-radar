---
name: "CS329Z Assignment 2: Building an Evaluation Task"
genre: "eval"
url: "https://github.com/cs329z/assignment2-evals"
repo: "cs329z/assignment2-evals"
license: "unknown"
stars: 61
language: "TeX"
created: "2026-11-01"
updated: "2026-11-10"
forks: 31
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2809
archived: false
flags: ["unverified"]
risk_notes: "授業課題用リポジトリです。READMEでは提出先をGradescope、リポジトリをprivateにするよう案内しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AventusXcom/status/2134832300412338378"]
fetched_at: "2026-12-21T05:36:52.705458+00:00"
---

# CS329Z Assignment 2: Building an Evaluation Task

## 出来ること

- AIエージェント評価タスクを作成する課題に取り組めます。READMEによると、課題資料、Section 3のHarborタスク例、各セクションの回答ファイルとレポートテンプレート、提出物の不足を確認するスクリプトが含まれます。

## 目的・背景

- StanfordのCS329Z「Engineering AI Agents」向けAssignment 2のスターターリポジトリです。課題の設問と採点内容は同梱の課題資料に記載されるとREADMEが案内しています。

## 依存関係

- README記載のセットアップ要件はuvとDockerです。依存関係はHarborとmatplotlibを固定しており、uv.lockも含まれます。

## 実行条件

- リポジトリのルートからコマンドをuv run経由で実行するようREADMEが案内しています。Apple Silicon MacでSection 3.2のSWE-bench課題を実行する場合は、事前にDOCKER_DEFAULT_PLATFORM=linux/amd64を設定するよう記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uvとDockerをインストールする。2. `cp .env.example .env`で.envを作成し、APIキーを設定する。.envはgitignore対象で、コミットしない。3. `uv sync`を実行し、`uv run harbor --version`でHarborを確認する。4. 課題資料を読んで作業し、提出前に`uv run python check_submission.py`を実行する。READMEは課題資料の全手順も参照するよう案内しています。

## 変更履歴

- 2026-12-21: 初回登録

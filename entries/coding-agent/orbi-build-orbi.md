---
name: "Orbi"
genre: "coding-agent"
url: "https://github.com/orbi-build/orbi"
repo: "orbi-build/orbi"
license: "AGPL-3.0"
stars: 275
language: "Python"
created: "2026-08-24"
updated: "2026-12-25"
forks: 33
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14312
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・実績はプロジェクト側の説明であり、独立した実機検証ではない。macOSでの実機動作はREADME上でも未検証。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131767284683386939"]
fetched_at: "2026-12-27T08:35:57.282272+00:00"
---

# Orbi

## 出来ること

- GitHub Issueに`ai-ready`ラベルを付けると、Issueをタスクとして処理し、隔離worktreeで計画・実装・テスト・検証を行う。RunnerがPRを作成し、独立レビュー、指摘修正、CI通過後のマージまで進める。リリース要求時はリリースゲートを実行し、タグとリリースノートを公開する。

## 目的・背景

- GitHub Issuesをタスクプールおよび状態の記録場所として使うソフトウェア配信システム。READMEでは、別のタスク管理システムやデータベース、キュー、常駐daemonを用意せず、コメント・PR・CIを通じて作業履歴を残す設計と説明している。

## 依存関係

- README記載の前提は、Python 3.14以上、uv、Piとそのprovider、GitHub CLI 2.99以上、GitHub認証、およびLinuxのsystemd user sessionまたはmacOSのlaunchd GUI session。通常運用では5分ごとにユーザースケジューラがtickを実行する。

## 実行条件

- READMEのQuick startでは、リポジトリをcloneしてuvでeditable installし、`orbi.toml`を設定後に`orbi setup --config orbi.toml`を実行する。初回確認として`PYTHONPATH=src python3 -m orbi.runner --config orbi.toml`を手動実行し、`orbi doctor --config orbi.toml`で状態を確認する。Issue処理にはGitHub CLIの事前認証が必要。macOSの実機動作はREADMEで未検証とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/orbi-build/orbi.git && cd orbi`、続けて`uv tool install --force --reinstall --editable --python python3 .`（Python 3.14以上が必要）。`src/orbi/example_config.toml`を`orbi.toml`へコピーし、`source_repos`に対象リポジトリを設定する。`orbi setup --config orbi.toml`を実行し、初回tickを`PYTHONPATH=src python3 -m orbi.runner --config orbi.toml`で確認する。詳細なモード選択とセットアップ手順はREADME掲載のGetting startedを参照。

## 変更履歴

- 2026-12-27: 初回登録

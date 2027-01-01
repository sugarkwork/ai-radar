---
name: "Unmark"
genre: "other"
url: "https://github.com/cdevroe/unmark"
repo: "cdevroe/unmark"
license: "unknown"
stars: 1632
language: "PHP"
created: "2013-12-30"
updated: "2026-12-28"
forks: 181
open_issues: 14
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 7760
archived: true
flags: ["unverified"]
risk_notes: "READMEによるとUnmarkは積極的な開発・保守を終了している。セルフホスト利用者にはUnmark 2026.2への更新と、既存のデータベース設定でdb_debugをFALSEにするよう案内されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137841093198909726"]
fetched_at: "2027-01-01T15:03:01.214027+00:00"
---

# Unmark

## 出来ること

- ブックマークを管理するToDoアプリ。READMEでは、Unmarkのホスト版やセルフホスト版、Readability、Pinboard、Delicious、Pocketなどからのインポートに対応すると説明されている。

## 目的・背景

- ブックマークを管理するためのオープンソースアプリ。READMEは、ホスト版の利用またはローカルへのインストール方法を案内している。

## 依存関係

- READMEのセルフホスト要件はApache 2.x、PHP 7.x以上、MySQL 5.7以上。ローカル利用にはDocker / Docker Composeが推奨されている。開発手順にはNode.jsのnpm、Grunt、Ruby、SASS gemも記載されている。

## 実行条件

- Docker Composeを使う場合、DockerとDocker Composeを用意し、リリースを展開してapplication/config/database-sample.phpをdatabase.phpに変更し、docker-compose up -dを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. DockerとDocker Composeをインストールする。2. GitHub Releasesから最新リリースを取得して展開する。3. application/config/database-sample.phpをapplication/config/database.phpに変更する。4. PowerShellまたはTerminalでdocker-compose up -dを実行する。

## 変更履歴

- 2027-01-01: 初回登録

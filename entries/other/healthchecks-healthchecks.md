---
name: "Healthchecks"
genre: "other"
url: "https://github.com/healthchecks/healthchecks"
repo: "healthchecks/healthchecks"
license: "BSD-3-Clause"
language: "Python"
created: "2015-06-25"
updated: "2026-12-28"
forks: 1078
open_issues: 63
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 26310
archived: false
stars: 10689
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137709181616652497"]
fetched_at: "2027-01-01T17:51:37.727754+00:00"
---

# Healthchecks

## 出来ること

- cronや定期タスクからHTTPリクエストまたはメールで届くpingを監視し、予定時刻までにpingがない場合に通知する。Webダッシュボード、API、通知連携、メールレポート、WebAuthn 2FA、チーム管理機能を備えるとREADMEに記載されている。

## 目的・背景

- 定期ジョブが実行されなかった、または遅れている状態を検知し、運用者へ知らせるための監視サービス。各チェックには期待するping間隔（Period）と、通知までの猶予時間（Grace Time）を設定でき、cron式による予定指定にも対応すると説明されている。

## 依存関係

- README記載の構成要素はPython 3.12以上、Django 6.1、PostgreSQL・MySQL・MariaDB。開発セットアップではrequirements.txtとrequirements-dev.txtのインストール手順が示されている。

## 実行条件

- ホスト型サービスのほか、Dockerfileと事前ビルド済みDockerイメージが案内されている。開発環境の例はDebian/Ubuntu向けpython3-venvを使い、仮想環境を作成して依存関係を導入する手順。READMEでは開発用の既定設定でSQLiteファイルを利用すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発環境の例: Python仮想環境を作成・有効化し、公式リポジトリをcloneしてrequirements.txtとrequirements-dev.txtをインストールする。プロジェクトディレクトリで`./manage.py migrate`、`./manage.py createsuperuser`を実行し、`./manage.py runserver`で起動する。メール通知にはSMTP設定が必要。

## 変更履歴

- 2027-01-01: 初回登録

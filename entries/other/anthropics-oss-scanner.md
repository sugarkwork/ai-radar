---
name: "Anthropic OSS Scanner"
genre: "other"
url: "https://github.com/anthropics/oss-scanner"
repo: "anthropics/oss-scanner"
license: "Apache-2.0"
stars: 2157
language: "Dockerfile"
created: "2026-10-08"
updated: "2026-12-26"
forks: 1445
open_issues: 201
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5203
archived: false
flags: ["unverified"]
risk_notes: "X投稿はClaude Codeの機能・資料を紹介していますが、このリポジトリのREADMEが説明するのはOSS脆弱性スキャナーです。投稿との関係は確認できません。スキャン結果はモデル生成で人手レビューされないとREADMEに記載されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2132701160502899067"]
fetched_at: "2026-12-26T13:15:25.162709+00:00"
---

# Anthropic OSS Scanner

## 出来ること

- READMEによると、登録されたOSSプロジェクトをビルドして脆弱性をスキャンし、検出内容を再現手順と、用意できる場合は修正案とともにメールで報告する。GitHubの非公開脆弱性報告も設定できる。報告はモデル生成で、人手レビューは行われない。

## 目的・背景

- Anthropicが重要なOSSリポジトリをセキュリティ脆弱性についてスキャンするサービスとして説明している。登録は `projects/<name>/` を追加するプルリクエストで行う。

## 依存関係

- 登録プロジェクト用Dockerfileで環境を設定し、依存関係をインストールしてビルドする。リポジトリ内の `tools/validate.py` と `tools/check` には、Git、Docker、Python 3、PyYAMLが必要とREADMEに記載されている。

## 実行条件

- 初期セットアップとビルドはネットワークアクセスありで行い、その後のセキュリティ監査はインターネット接続なしで実行する。プロジェクト側は `repo`、`primary_contact` と、所定の場所にDockerfileを用意する必要がある。メールアドレスは公開される。利用にはOSS Scannerの規約が適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `templates/project.yaml` を基に設定を作成し、`repo` と `primary_contact` を指定する。
2. Dockerfileを自分のリポジトリ内に置いて `dockerfile` で指定するか、`projects/<name>/Dockerfile` として登録PRに含める。
3. 必要に応じて脅威モデル、報告形式、パッチ形式のガイドを追加する。
4. `projects/<name>/` を追加するプルリクエストを開く。READMEは事前確認用に `tools/validate.py` と `tools/check <name>` を案内している。

## 変更履歴

- 2026-12-26: 初回登録

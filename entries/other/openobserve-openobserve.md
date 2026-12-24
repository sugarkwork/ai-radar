---
name: "OpenObserve"
genre: "other"
url: "https://github.com/openobserve/openobserve"
repo: "openobserve/openobserve"
license: "AGPL-3.0"
stars: 23493
language: "TypeScript"
created: "2023-02-02"
updated: "2026-12-24"
forks: 1244
open_issues: 332
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1467505
archived: false
flags: ["unverified"]
risk_notes: "README記載の「最大140倍のストレージコスト削減」などの性能・コスト比較は作者側の主張で、独立した実測としては確認していません。READMEの抜粋からは、詳細な依存関係や追加の実行条件を確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135754552800366712"]
fetched_at: "2026-12-24T05:28:45.609058+00:00"
---

# OpenObserve

## 出来ること

- ログ、メトリクス、トレース、RUM、ダッシュボード、アラート、インシデントなどを扱う統合 observability platform。ログとトレースはSQL、メトリクスはSQLまたはPromQLでクエリできるとREADMEに記載されています。

## 目的・背景

- READMEでは、ログ・メトリクス・トレースなどを単一のプラットフォームで扱い、複雑さやコストを抑えることを目的として説明しています。コスト削減や性能に関する数値はREADME上の主張です。

## 依存関係

- 提供されたREADME抜粋では、依存関係の詳細は確認できません。

## 実行条件

- READMEにはDockerでの起動例があります。データ用ボリュームを指定し、ポート5080を公開して、初期ユーザーのメールアドレスとパスワードを環境変数で設定する手順です。抜粋からは詳細なOS要件や必要リソースは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker例に従い、`public.ecr.aws/zinclabs/openobserve:latest` イメージを起動します。`ZO_ROOT_USER_EMAIL` と `ZO_ROOT_USER_PASSWORD` を設定し、ポート5080を公開します。その後、README記載のアクセス先を開いて設定した認証情報でログインします。

## 変更履歴

- 2026-12-24: 初回登録

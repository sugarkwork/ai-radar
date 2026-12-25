---
name: "Casdoor"
genre: "other"
url: "https://github.com/casdoor/casdoor"
flags: ["unverified"]
risk_notes: "READMEでは試用用コンテナのデータはコンテナ削除時に失われ、本番用途を想定していないと明記されている。個別プロトコルの相互運用性やセキュリティ性能は独立確認していない。"
repo: "casdoor/casdoor"
stars: 15165
forks: 1963
open_issues: 88
size_kb: 55713
language: "Go"
created: "2020-10-22"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136160980719587560"]
fetched_at: "2026-12-25T05:26:29.616928+00:00"
---

# Casdoor

## 出来ること

- READMEによると、SSO・認証サーバーと管理用Webコンソールを提供する。OAuth 2.0、OIDC、SAML 2.0、CAS、LDAP、SCIM 2.0、WebAuthn、TOTP/MFA、MCPを扱い、Google WorkspaceやMicrosoft Entra IDなどと接続できる。CasbinによるACL、RBAC、ABACなどの認可モデルを設定できるとしている。

## 目的・背景

- アプリケーションからログイン処理を委譲し、ユーザーディレクトリ、トークン発行、組織や認証プロバイダーの管理をまとめるための基盤。READMEは複数の認証プロトコルで同じユーザー情報を利用する構成を説明している。

## 依存関係

- READMEでは自己ホスト構成をGoバイナリとデータベースで説明している。試用イメージはSQLiteとサンプルデータを同梱する。Docker Compose構成はMySQL 8を使用し、GoバックエンドとReactフロントエンドをソースからビルドする。

## 実行条件

- 試用にはDockerを使用する。READMEは全機能入りイメージを評価用とし、本番用途を想定していない。永続化や運用を伴う構成には別の導入手順が必要。READMEにはDocker Compose、Kubernetes上のHelm、ソースビルドの選択肢もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの評価手順は `docker run -p 8000:8000 casbin/casdoor-all-in-one` を実行し、サインイン画面で組織 `built-in`、ユーザー名 `admin`、パスワード `123` を別々の欄に入力する。公開ネットワークへのポート公開に注意する。

## 変更履歴

- 2026-12-25: 初回登録

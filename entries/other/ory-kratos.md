---
name: "Ory Kratos"
genre: "other"
url: "https://github.com/ory/kratos"
repo: "ory/kratos"
license: "Apache-2.0"
stars: 14071
language: "Go"
created: "2018-05-29"
updated: "2026-07-29"
forks: 1225
open_issues: 243
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 98364
archived: false
flags: ["unverified"]
risk_notes: "READMEはOSS版を実験・試作・重要度の低いワークロード向けと説明し、業務上重要なシステムでは商用契約を推奨している。OSS版にない機能やセキュリティ更新、SLA等の条件はOry Enterprise Licenseに関わる。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2137540319344275965"]
fetched_at: "2027-01-02T00:23:24.827970+00:00"
---

# Ory Kratos

## 出来ること

- APIファーストのID・ユーザー管理システム。自己サービスのログインと登録、アカウント検証・復旧、多要素認証、プロフィール・アカウント管理、IDスキーマと属性、ライフサイクル管理用Admin APIを提供するとREADMEに記載。ブラウザおよびネイティブアプリのフローに対応し、HTTP API経由でUIフレームワークと連携する設計と説明されている。

## 目的・背景

- アプリケーションごとに認証・ID管理ロジックを作り直す負担を減らし、ログイン、登録、復旧、検証、プロフィール管理のフローをサービスとして提供する。OAuth2/OIDCの認可サーバーやトークン発行機能が必要な移行では、READMEはOry Hydraとの併用を案内している。

## 依存関係

- READMEは、PostgreSQL、MySQL、CockroachDBなどのデータベース設定に対応すると案内。個別の依存バージョンや必要な構成はインストールガイドを参照。

## 実行条件

- 自己ホストの導入ガイドはLinux、macOS、Windows、Dockerへのインストール、Kubernetes等へのデプロイを案内している。READMEのクイックスタートはOry CLIとOry Networkのプロジェクト作成を使う手順。自己ホストの実行要件やバージョン別の詳細はREADME内の公式インストールガイドを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイックスタートは、Ory CLIをインストールし、`ory auth`で認証した後、`ory create project --create-workspace "Ory Open Source" --name "GitHub Quickstart" --use-project`でプロジェクトを作成し、`ory open ax login`を実行する流れ。これはOry Networkを試す手順として掲載されている。

## 変更履歴

- 2027-01-02: 初回登録

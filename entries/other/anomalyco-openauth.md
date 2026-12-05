---
name: "OpenAuth"
genre: "other"
url: "https://github.com/anomalyco/openauth"
repo: "anomalyco/openauth"
flags: ["unverified"]
risk_notes: "READMEではベータ版とされている。投稿にあるストレージ実装の選択肢や各実行環境での具体的な条件は、添付READMEの範囲では詳細を確認できない。"
stars: 7463
forks: 323
open_issues: 151
size_kb: 3232
language: "TypeScript"
created: "2024-11-12"
updated: "2026-11-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2120775601879732708"]
fetched_at: "2026-12-05T21:17:19.314371+00:00"
---

# OpenAuth

## 出来ること

- READMEによると、OpenAuthはOAuth 2.0仕様に基づく認証プロバイダーで、単独サービスとしてデプロイするか既存アプリに組み込める。GoogleやGitHubなどの外部プロバイダー、メール／パスワードやPINコードの組み込みフローに対応し、テーマ変更可能なUIを利用または省略できる。

## 目的・背景

- READMEは、単一アプリ向けライブラリやSaaS型の認証サービスとは異なり、自分のインフラで複数アプリ向けの認証サーバーを運用する構成を説明している。ユーザー管理自体は対象にせず、認証成功時のコールバックで利用者側が検索・作成する。

## 依存関係

- READMEのチュートリアルでは、認証サーバーを作るために `@openauthjs/openauth` の `issuer` 関数を使い、プロバイダー、ストレージ、subjects、成功時コールバックを設定する。subjectsの例ではValibotを利用している。実運用に必要な依存関係の全容はREADMEの添付範囲からは確認できない。

## 実行条件

- READMEはNode.js、Bun、AWS Lambda、Cloudflare Workersへのデプロイに対応すると説明している。OpenAuthはHonoを基盤にしている。投稿者が挙げた各環境での実動作は独立に検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのチュートリアルでは、`@openauthjs/openauth` から `issuer` を読み込み、GitHubプロバイダーにクライアントID・シークレット・スコープを設定する。次にsubjectsの形を定義し、認証成功コールバックでユーザーを検索または作成して `ctx.subject(...)` を返す。パスワードフローでは `PasswordProvider` と `PasswordUI` を使い、確認コード送信処理を設定する。READMEはすぐ試す場合にexamplesフォルダーのコード例を参照するよう案内している。

## 変更履歴

- 2026-12-05: 初回登録

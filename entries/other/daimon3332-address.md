---
name: "Address"
genre: "other"
url: "https://github.com/daimon3332/address"
repo: "daimon3332/address"
license: "MIT"
stars: 2325
language: "JavaScript"
created: "2026-07-15"
updated: "2026-11-22"
forks: 348
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 58
size_kb: 13907
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応地域・必要条件は配布者の説明であり、独立した動作検証はしていない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119809234745385126"]
fetched_at: "2026-11-25T12:15:25.682952+00:00"
---

# Address

> 出典の確認日時: 2026-11-25 12:14 UTC ～ 2026-11-25 12:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 実在する住所の生成、地域・郵便番号による絞り込み、結果のコピー・エクスポート・お気に入り保存に対応するとREADMEに記載。住所の出典・精度・座標を付与し、Web画面とBearer認証付きJSON APIを提供する。READMEによると、対応地域は27か国・地域。

## 目的・背景

- フォームや決済画面のテスト、住所形式の検証、物流のデモなど、実在する住所が必要な用途向け。公式住所レジストリ、オープン地図データ、検証済みジオコーディング結果を住所データの出典として挙げている。

## 依存関係

- Docker Compose構成はアプリ、PostgreSQL、マイグレーション、同期サービスを起動する。外部プロバイダーのキーなしでもオープンデータで動作し、特定地域のデータ拡張やオンライン翻訳には任意のプロバイダー設定を利用できるとREADMEに記載。

## 実行条件

- README記載の要件はLinux（AMD64またはARM64）、Docker Engine 24以降とDocker Compose v2、RAM 4 GB（大規模地域の初回インポートでは8 GB以上を推奨）。公開運用ではHTTPSリバースプロキシの利用を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、デプロイ用ディレクトリを作成し、リポジトリのdocker-compose.ymlを取得して、`docker compose up -d`を実行する。`docker compose ps`で起動状態を確認し、初回サインイン後に管理者パスワードを変更する。API利用には管理画面でAPIトークンを作成する。

## 変更履歴

- 2026-12-05: 初回登録

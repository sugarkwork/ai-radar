---
name: "ZITADEL"
genre: "other"
url: "https://github.com/zitadel/zitadel"
repo: "zitadel/zitadel"
stars: 15911
forks: 1517
open_issues: 1100
size_kb: 601562
language: "Go"
created: "2020-03-16"
updated: "2026-12-23"
archived: false
license: "AGPL-3.0"
commits_30d: 60
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136160980719587560"]
fetched_at: "2026-12-25T05:26:22.376349+00:00"
---

# ZITADEL

## 出来ること

- READMEによると、SSO、MFA、パスキー、OIDC、SAML、SCIM、RBACを提供する。組織・プロジェクト単位の管理、サービスアカウント認証、監査ログ連携にも対応する。REST、gRPC、connectRPC経由で統合できる。

## 目的・背景

- SaaSやB2Bサービス向けの認証・アクセス管理基盤。READMEでは、マルチテナント構成とAPI中心の設計を特徴として挙げている。

## 依存関係

- READMEのセルフホスト手順ではDocker Composeを使用する。個別の依存サービスやバージョン要件は添付READMEの取得範囲では確認できない。

## 実行条件

- READMEにはDocker ComposeとKubernetesのデプロイ先が案内されている。Composeの例では設定ファイルを取得し、.envを作成して起動する。必要なCPU・メモリ容量は取得範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCompose例に従い、deploy/compose/docker-compose.ymlと.env.exampleを取得し、.env.exampleを.envにコピーする。設定を確認してdocker compose up -d --waitで起動する。API統合は公式Quick StartとV2 APIリファレンスを参照する。

## 変更履歴

- 2026-12-25: 初回登録

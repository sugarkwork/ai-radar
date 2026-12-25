---
name: "Falco"
genre: "other"
url: "https://github.com/falcosecurity/falco"
repo: "falcosecurity/falco"
license: "Apache-2.0"
stars: 9750
language: "C++"
created: "2016-01-19"
updated: "2026-12-21"
forks: 1140
open_issues: 67
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 38
size_kb: 22908
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136491910743351784"]
fetched_at: "2026-12-25T23:19:47.222487+00:00"
---

# Falco

## 出来ること

- Linux上でカーネルイベント（システムコールなど）を監視し、カスタムルールに基づいて異常な挙動や潜在的なセキュリティ脅威を検知・通知します。コンテナランタイムやKubernetesのメタデータをイベントに加えられ、収集したイベントをSIEMやデータレイクで分析できます。

## 目的・背景

- 本番環境などでのランタイムセキュリティ監視を目的とするクラウドネイティブ向けツールです。AIエージェント専用の機能ではありません。

## 依存関係

- READMEには、カーネルドライバーなどの主要機能を提供するコアライブラリが別リポジトリ（falcosecurity/libs）にあると記載されています。環境ごとの依存関係の詳細は、公式セットアップ資料を参照してください。

## 実行条件

- 公式READMEの説明では対象OSはLinuxです。対応アーキテクチャとしてx86_64とaarch64がREADMEに示されています。具体的な環境互換性は導入前に公式セットアップ資料で確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEは初回利用者にGetting Startedガイド、本番導入にはSetupドキュメントを案内しています。導入前に環境互換性と検知目標を確認し、適切なビルドとSIEMまたはデータレイク連携を計画するよう推奨しています。

## 変更履歴

- 2026-12-25: 初回登録

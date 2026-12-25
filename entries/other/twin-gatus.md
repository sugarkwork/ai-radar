---
name: "Gatus"
genre: "other"
url: "https://github.com/TwiN/gatus"
repo: "TwiN/gatus"
stars: 13215
forks: 974
open_issues: 485
size_kb: 35937
language: "Go"
created: "2019-09-04"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 37
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2133367762613358653"]
fetched_at: "2026-12-25T07:58:21.956841+00:00"
---

# Gatus

## 出来ること

- HTTP、ICMP、TCP、DNSによるサービス監視を設定できる。ステータスコード、応答時間、証明書の有効期限、レスポンス本文などを条件で評価し、Slack、PagerDuty、Discordなどと通知を連携できる。

## 目的・背景

- 開発者向けのヘルスダッシュボード。READMEでは、実際の利用者からのアクセスがない場合にも定期的なチェックを設定し、障害を早期に検知できる可能性を説明している。

## 依存関係

- READMEのクイックスタートではDockerとGatusのコンテナイメージを使用する。通知連携には選択した通知先の設定が必要。

## 実行条件

- Dockerで8080番ポートを公開する起動例がある。GitHub Container RegistryまたはDocker Hubのstableタグを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの起動例に従い、docker run -p 8080:8080 --name gatus ghcr.io/twin/gatus:stable を実行する。詳細な監視設定はREADMEのUsageとConfigurationを参照する。

## 変更履歴

- 2026-12-25: 初回登録

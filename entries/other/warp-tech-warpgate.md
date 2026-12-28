---
name: "Warpgate"
genre: "other"
url: "https://github.com/warp-tech/warpgate"
repo: "warp-tech/warpgate"
license: "Apache-2.0"
stars: 8611
language: "Rust"
created: "2022-02-05"
updated: "2026-12-28"
forks: 490
open_issues: 302
commits_30d: 73
commit_cadence: "daily"
commits_90d: 100
size_kb: 17158
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RoundtableSpace/status/2130765679007600745"]
fetched_at: "2026-12-28T13:34:30.960101+00:00"
---

# Warpgate

## 出来ること

- SSH、HTTPS、Kubernetes、MySQL、PostgreSQL、RDP、VNCの接続を受け付け、設定した接続先へ仲介する。ユーザーごとに接続先を割り当てられ、ブラウザーからのSSH・RDP・VNC接続や、ネイティブクライアントを使う接続に対応するとREADMEは説明している。セッションのライブ表示・記録・再生や、TOTP・OpenID Connectによる認証機能もREADMEに記載されている。これらの機能や効果はプロジェクトの説明に基づき、独立した動作確認はしていない。

## 目的・背景

- DMZなどに配置してネットワーク内のホストやURLへのアクセスをユーザー単位で管理し、接続を仲介・監査するためのセルフホスト型サービス。READMEは、接続先へクライアント透過的に転送する方式を説明している。

## 依存関係

- READMEは「Single binary with no dependencies.」と説明している。ソースからビルドする場合はRust、Node.js、NPMが必要で、タスク実行にJustを使う。

## 実行条件

- READMEにはDMZまたはbastion host上にサービスとして配置する説明がある。OSや実行時の詳細な要件はREADMEの提示内容では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `warpgate setup`を実行して対話形式で設定ファイルとポート割り当てを生成する。続けて公式READMEからGetting startedまたはDocker向けGetting startedの手順を参照する。

## 変更履歴

- 2026-12-28: 初回登録

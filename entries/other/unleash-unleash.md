---
name: "Unleash"
genre: "other"
url: "https://github.com/Unleash/unleash"
repo: "Unleash/unleash"
stars: 14406
forks: 938
open_issues: 32
size_kb: 319061
language: "TypeScript"
created: "2014-09-29"
updated: "2026-12-24"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136144874319593900"]
fetched_at: "2026-12-25T05:35:55.517123+00:00"
---

# Unleash

## 出来ること

- 機能フラグを一覧管理し、対象ユーザーやセグメントに応じた有効化、段階的な公開、機能の停止を設定できる。READMEによると公式SDKは15種類、コミュニティSDKは15種類以上。

## 目的・背景

- コードのデプロイと機能の公開を分離し、公開対象やタイミングを制御する。READMEでは本番データを用いたテストや複数機能の並行開発への活用を説明している。

## 依存関係

- READMEのDocker Composeによるローカル構築にはGitとDockerが必要。Node.jsでソースから起動する場合は貢献ガイドを参照する。アプリへの組み込みには対応SDKを使用する。

## 実行条件

- READMEのローカル構成では localhost:4242 を使用する。本番セルフホストには永続的なサーバーが必要。SDKの接続先とトークンは構成に応じて設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリをcloneし、unleashディレクトリで docker compose up -d を実行する。ブラウザーで localhost:4242 を開く。対象アプリのSDKを導入し、Compose構成に対応するAPI URLとトークンを設定する。Javaの例では unleash.isEnabled("AwesomeFeature") で分岐する。

## 変更履歴

- 2026-12-25: 初回登録

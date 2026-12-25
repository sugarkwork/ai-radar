---
name: "GrowthBook"
genre: "other"
url: "https://github.com/growthbook/growthbook"
license: "unknown"
repo: "growthbook/growthbook"
stars: 8745
forks: 951
open_issues: 1015
size_kb: 333164
language: "TypeScript"
created: "2021-05-07"
updated: "2026-12-24"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136144874319593900"]
fetched_at: "2026-12-25T05:35:52.375165+00:00"
---

# GrowthBook

## 出来ること

- 機能フラグの対象条件設定、段階的ロールアウト、機能実験を管理する。READMEによると、SQLベースの指標定義、実験統計、製品分析ダッシュボード、REST API、MCPサーバーも提供する。

## 目的・背景

- 機能の公開範囲を制御し、実験と製品分析を同じ基盤で扱うためのオープンコア製品。

## 依存関係

- READMEのセルフホスト手順はDocker Composeを使用する。公開済みDockerイメージの取得にはレジストリ認証情報は不要。リポジトリのDockerfileからビルドする場合は、dhi.ioへの初回ログインが必要と記載されている。

## 実行条件

- セルフホストにはGitとDocker Composeを使用する。Dockerfileからのビルドには無料Dockerアカウントによるdhi.io認証が必要。OSや最低メモリの条件は添付READMEに記載なし。コードの大部分はMIT、一部は商用のGrowthBook Enterprise Licenseに従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/growthbook/growthbook.git`
2. `cd growthbook`
3. `docker compose up -d`
4. 詳細設定はREADMEが参照するセルフホスト手順を参照。添付READMEではアクセス先URLが省略されている。

## 変更履歴

- 2026-12-25: 初回登録

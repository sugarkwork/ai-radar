---
name: "DataHub"
genre: "other"
url: "https://github.com/datahub-project/datahub"
repo: "datahub-project/datahub"
stars: 13152
forks: 3790
open_issues: 1518
size_kb: 685809
language: "Python"
created: "2015-11-18"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136507010380132387"]
fetched_at: "2026-12-25T23:16:52.796225+00:00"
---

# DataHub

## 出来ること

- READMEでは、データの検索・理解・ガバナンスに使うコンテキスト基盤と説明されています。150以上の連携機能でデータスタックの情報を集め、MCP経由でAIエージェントに提供するとしています。

## 目的・背景

- リポジトリ内のコードだけでは分からない、テーブルの意味、依存する利用先、変更時の影響などの情報をエージェントが参照できるようにする目的がREADMEに記載されています。

## 依存関係

- READMEの接続手順では、利用するAIツールまたはMCPクライアントと、DataHub CloudまたはセルフホストのDataHub Coreを使います。

## 実行条件

- Cloud接続にはテナントごとのMCP URLとDataHubアカウントを使うとREADMEにあります。Coreはクイックスタート後のMCP URLを使う構成です。OSや詳細な実行要件は添付READMEの範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の接続方法に従い、Cloudでは自分のテナントURL `https://<tenant>.acryl.io/mcp` を使ってサインインします。Coreではクイックスタート後に得られるURLを使い、利用するクライアントのMCP設定に登録します。

## 変更履歴

- 2026-12-25: 初回登録

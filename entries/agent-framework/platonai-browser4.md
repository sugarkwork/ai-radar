---
name: "Browser4"
genre: "agent-framework"
url: "https://github.com/platonai/Browser4"
repo: "platonai/Browser4"
license: "Apache-2.0"
stars: 1206
language: "Kotlin"
created: "2018-03-12"
updated: "2026-12-23"
forks: 155
open_issues: 85
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 111321
archived: false
flags: ["unverified"]
risk_notes: "READMEにある「1台あたり1日10万〜20万件の複雑なページ訪問を想定」などの性能説明はプロジェクト側の主張で、独立した測定結果ではありません。提示されたREADME範囲では、導入手順の詳細な前提条件と対応自然言語は確認できません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Chenfacai0/status/2135648603725234365"]
fetched_at: "2026-12-23T23:45:59.671932+00:00"
---

# Browser4

## 出来ること

- READMEによると、Browser4はCLI、MCP、エージェント用バックエンドを通じて実ブラウザーを操作するツールです。ナビゲーション、クリック、入力、ページスナップショット、クロール、データ抽出などを案内しています。X-SQLやCSSセレクターによる抽出、HTMLコーパスのMLクラスタリングも記載されています。

## 目的・背景

- READMEは、複数のブラウザーを同じワークフローで操作し、ページ操作・データ抽出・大規模処理に適した手段を選べることを目的として説明しています。

## 依存関係

- 提示されたREADME範囲では、導入に必要な依存関係を特定できません。

## 実行条件

- READMEには、CLIからの操作例と、LLMによる抽出にはLLMキーが必要との記載があります。導入手順や対応OSなどの詳しい実行条件は、提示された範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの対話型ターミナル例では、`browser4-cli agent run -i` を実行して対話セッションを開始し、タスクを入力します。ページ操作例では `browser4-cli open --headed https://example.com/login`、`browser4-cli snapshot -i --boxes`、`browser4-cli fill e3 "user@example.com"` の順に操作します。これらはREADMEに記載された手順であり、この確認では実行していません。

## 変更履歴

- 2026-12-23: 初回登録

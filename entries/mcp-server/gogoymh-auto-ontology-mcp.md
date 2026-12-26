---
name: "Auto Ontology MCP"
genre: "mcp-server"
url: "https://github.com/gogoymh/auto-ontology-mcp"
flags: ["unverified"]
risk_notes: "入力されたREADME本文は途中で切れており、投稿にある接続文字列の保存方法、MySQL・DuckDBの実サーバーでの未検証、SQLの具体的な安全策や上限設定は、この本文から確認できません。これらは投稿者の説明として扱い、READMEで確認済みの仕様とは区別してください。"
repo: "gogoymh/auto-ontology-mcp"
stars: 667
forks: 90
open_issues: 0
size_kb: 4413
language: "Python"
created: "2026-11-06"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2124081650598293942"]
fetched_at: "2026-12-26T10:52:44.358592+00:00"
---

# Auto Ontology MCP

## 出来ること

- 公式READMEによると、MCPクライアント内のモデルが用語を作成し、結合を確認し、オントロジーと実データに照らして検査したSQLでデータベースに質問できます。個人用ナレッジベースでは、記録・概念リンク・検索可能な文章・出典情報を保存し、Obsidian向けにエクスポートできます。

## 目的・背景

- READMEは、生のスキーマだけを見たモデルが誤った列や結合を選び、実行できるが誤った結果を返す問題を挙げています。オントロジー上の結合経路や実データの値・範囲を利用して、SQLの確認を支援する構成です。

## 依存関係

- READMEのQuick startではuvが必要とされています。READMEは、言語処理をMCPクライアント内のモデルが担い、このサーバーはプロファイリング、キー推定、SQL検証、読み取りクエリをローカルSQLiteで実行すると説明しています。

## 実行条件

- READMEのバッジにはPython 3.12以上、MCPのstdioおよびstreamable HTTP対応とあります。Quick startにはuvを使うセットアップ例が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、デモ環境を `uvx --from git+https://github.com/gogoymh/auto-ontology-mcp auto-ontology-mcp demo` で用意し、その後CursorまたはVS CodeなどのMCPクライアントに接続します。

## 変更履歴

- 2026-12-26: 初回登録

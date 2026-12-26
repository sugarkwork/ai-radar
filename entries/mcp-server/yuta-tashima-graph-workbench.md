---
name: "Graph Workbench"
genre: "mcp-server"
url: "https://github.com/yuta-tashima/graph-workbench"
repo: "yuta-tashima/graph-workbench"
flags: ["unverified"]
risk_notes: "READMEは通常のCodexを通したエンドツーエンド利用と本番での自律動作は確立していないと明記。review-required は静的な阻害要因が現在ないことを示すだけで、正しさや実行時挙動の証明ではない。人によるレビューと独立テストが必要。"
stars: 3
forks: 0
open_issues: 0
size_kb: 254
language: "JavaScript"
created: "2026-12-25"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136834605219266607"]
fetched_at: "2026-12-26T15:31:07.407604+00:00"
---

# Graph Workbench

## 出来ること

- AIが階層や複数種類のエッジを含む有向グラフを作成・更新し、人が読み取り専用ビューアで複合ノードの内部や影響範囲を確認できます。ノードにはファイルパス・シンボル・行・ハッシュのソース参照を持たせられます。レビューしたグラフからタスク契約を生成し、実装後にアンカー、静的呼び出し観測、独立テスト結果を確認する流れです。JS/TS/Javaの静的呼び出し解析、Git差分比較、パッチプレビュー、古いハッシュの拒否もREADMEに記載されています。

## 目的・背景

- AIに直接ファイルを書き換えさせる前に、ソフトウェアや業務プロセスの構造を可視化して人がレビューし、その構造を実装契約として渡すためのローカル設計レビュー用ツールです。READMEによると、フローチャート編集ツール、ビジュアルプログラミング言語、実行エンジンではありません。

## 依存関係

- ローカル実行にはNode.js 22以上が必要です。Gitはリビジョン比較に使用し、Java解析にはJDK 17以上（21推奨）、レイアウトには任意でGraphvizを使用します。グラフビューアと通常のテストにOllamaは不要です。

## 実行条件

- リポジトリを取得した後、`npm ci --ignore-scripts`、`npm run build`、`npm test`、`npm start`を実行し、プロセスが表示するloopback URLを開いてread tokenを入力します。既存ファイルを上書きせずグラフを作る例は `node src/cli.mjs init --root /path/to/project --file graphs/design.graph.json --id my-graph --title "My design"`。READMEはUIが主に日本語と説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AIクライアントにプロジェクト内のグラフ作成・更新を依頼し、ローカルの読み取り専用ビューアで確認します。変更をプレビューして影響ノードを調べ、特定の変更を許可した後、レビュー済みグラフからタスク契約を生成してAIに渡します。実装後は更新されたアンカー、静的呼び出し観測、独立テスト結果を確認します。stdio MCP対応クライアントではREADMEの設定例にある `node /path/to/graph-workbench/src/mcp.mjs --root /path/to/project` を登録できます。小規模モデル向けに `--tools graph_scope,graph_node,graph_source,graph_validate` でツールを絞る方法も記載されています。

## 変更履歴

- 2026-12-26: 初回登録

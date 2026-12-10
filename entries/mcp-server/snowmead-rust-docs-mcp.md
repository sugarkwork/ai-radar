---
name: "rust-docs-mcp"
genre: "mcp-server"
url: "https://github.com/snowmead/rust-docs-mcp"
repo: "snowmead/rust-docs-mcp"
license: "MIT"
stars: 164
language: "Rust"
created: "2025-06-13"
updated: "2026-11-18"
forks: 13
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3962
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "公式READMEが、人間の監督なしにLLMで作成した実験プロジェクトと明記している。 作者は本プロジェクトを「entirely vibe coded」「created as an experiment」と説明している。READMEでNightlyツールチェーンが必要という記述は確認できず、必要なツールチェーンとOS別の実行条件は不明。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/meow2149/status/2130928527495311397"]
fetched_at: "2026-12-10T23:44:35.623616+00:00"
---

# rust-docs-mcp

## 出来ること

- 公式READMEによると、crates.io・GitHubリポジトリ・ローカルパスのcrateをキャッシュし、ドキュメント検索、項目の署名や詳細・ソース取得、依存関係分析、モジュール構造の表示に使うMCPサーバー。キャッシュ後のオフライン利用もREADMEに記載されている。これらはREADME上の説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、学習データの古さやドキュメント取得の手間により、エージェントが新しいRust crateのAPIを扱いにくいという課題を挙げ、crateのドキュメント・ソース・依存関係をローカルにキャッシュして調べる仕組みとして説明している。効果は作者の説明で、独立実測ではない。

## 依存関係

- READMEはモジュール構造生成に`cargo-modules`を統合すると記載。ビルド時の依存関係や必須ツール一覧は、確認できたREADMEの内容からは特定できない。

## 実行条件

- READMEにはキャッシュ先を`--cache-dir`または`RUST_DOCS_MCP_CACHE_DIR`で指定する例がある。GitHubの非公開リポジトリへのアクセスやAPIレート制限の引き上げには`GITHUB_TOKEN`を設定すると説明している。OS別の要件や必要なRustツールチェーンのバージョンはREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のMCPツールを使う。crateを取得するには`cache_crate`に`source_type`と対象情報を指定する。crates.ioの場合はcrate名と完全なバージョン、GitHubの場合はリポジトリURLとbranchまたはtag、ローカルの場合はpathを指定する。例：`{"crate_name":"serde","source_type":"cratesio","version":"1.0.215"}`。取得後は`search_items_preview`で検索し、必要に応じて`get_item_details`、`get_item_docs`、`get_item_source`、`get_dependencies`を使う。機能名と手順は公式READMEに基づき、実用・再現性は未確認。

## 変更履歴

- 2026-12-10: 初回登録

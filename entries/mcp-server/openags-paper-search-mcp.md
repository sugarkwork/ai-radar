---
name: "Paper Search MCP"
genre: "mcp-server"
url: "https://github.com/openags/paper-search-mcp"
repo: "openags/paper-search-mcp"
license: "MIT"
stars: 3384
language: "Python"
created: "2025-04-06"
updated: "2026-10-02"
forks: 332
open_issues: 34
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 46
size_kb: 1836
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたプラットフォーム別の動作結果はリポジトリ内テストに基づく作者側の報告で、独立検証ではない。検索・全文取得の可否は提供元や個別レコード、API制限により異なる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2137213415164940543"]
fetched_at: "2026-12-27T20:00:49.890633+00:00"
---

# Paper Search MCP

## 出来ること

- arXiv、PubMed、bioRxiv、Semantic Scholar、Crossref、OpenAlex、Europe PMCなど複数の学術情報源を対象に論文検索を行い、結果を標準化・重複排除する。`download_with_fallback` は提供元のオープンアクセスリンク等を順に試し、利用可能な場合にPDF取得とテキスト抽出を行う。READMEのプラットフォーム別能力表はリポジトリの統合テスト結果として掲載された作者側の報告であり、各レコードでの取得を保証しない。

## 目的・背景

- 複数の学術情報源を組み合わせ、検索・DOI補完・合法な全文取得経路を使うAI支援研究ワークフロー向けのMCPサーバー。公開・オープンな情報源を優先し、APIキーは安定性や利用上限などを改善する場合の任意設定とする方針。

## 依存関係

- Pythonベース。READMEはPython 3.10以上を示し、uv、pip、Docker、Smithery等の導入方法を案内している。連携先によって任意のAPIキーを設定できる。

## 実行条件

- MCPサーバーはstdio（既定）、SSE、streamable HTTPに対応。HTTPは既定で127.0.0.1にbindする。OAuth保護モードは外部認可サーバーとissuer/JWKS/resource/audience/scope等の設定を要し、stdio認証とは独立。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のuvx方式では `uvx paper-search-mcp` で起動できる。MCPクライアント側にサーバー設定を追加して接続する。クライアント別の設定例、永続インストール、Docker、ソースからの起動方法もREADMEに掲載。

## 変更履歴

- 2026-12-27: 初回登録

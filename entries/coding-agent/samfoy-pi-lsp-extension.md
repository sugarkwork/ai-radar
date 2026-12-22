---
name: "pi-lsp-extension"
genre: "coding-agent"
url: "https://github.com/samfoy/pi-lsp-extension"
repo: "samfoy/pi-lsp-extension"
license: "MIT"
stars: 43
language: "TypeScript"
created: "2026-03-10"
updated: "2026-09-24"
forks: 28
open_issues: 18
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 18
size_kb: 284
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134182018527232490"]
fetched_at: "2026-12-22T12:26:56.685944+00:00"
---

# pi-lsp-extension

## 出来ること

- Pi に LSP サーバーを接続し、診断、シンボル情報、定義・参照検索、リネームのプレビュー、コードアクション、補完などを利用できる。READMEによると、LSPが起動していない場合に一部ツールはtree-sitterへフォールバックし、LSPが稼働中ならwrite/edit後に変更ファイルのエラーを結果へ自動追加する。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、この拡張をPiのコーディングエージェントにLSPサーバーを統合し、IDEで使われる言語情報をLLMから利用可能にするものと説明している。

## 依存関係

- 利用する言語に応じた言語サーバーのインストールが必要。READMEの例はTypeScript/JavaScript（typescript-language-serverとtypescript）、Python（pyright）、Rust（rust-analyzer）、Go（gopls）、Java（jdtls）。

## 実行条件

- Piの拡張としてインストールして使用する。言語サーバーは該当言語のファイルでツールを初めて使ったときに遅延起動する。`.pi-lsp.json`で起動時の自動起動や言語サーバー設定を指定でき、設定変更はPiセッションの再起動後に反映される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドでインストールする: `pi install npm:pi-lsp-extension`。GitHubからの場合は `pi install git:github.com/samfoy/pi-lsp-extension`。利用する言語サーバーを別途インストールしてから、対象言語のファイルでLSPツールを使用する。

## 変更履歴

- 2026-12-22: 初回登録

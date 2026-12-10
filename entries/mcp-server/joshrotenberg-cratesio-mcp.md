---
name: "cratesio-mcp"
genre: "mcp-server"
url: "https://github.com/joshrotenberg/cratesio-mcp"
repo: "joshrotenberg/cratesio-mcp"
license: "Apache-2.0"
stars: 27
language: "Rust"
created: "2026-02-22"
updated: "2026-12-04"
forks: 5
open_issues: 2
commits_30d: 20
commit_cadence: "daily"
commits_90d: 33
size_kb: 1102
archived: false
flags: ["unverified"]
risk_notes: "READMEにある公開ホストの稼働状況や、各ツールの実用性・監査結果の網羅性は独立確認していない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/meow2149/status/2130928527495311397"]
fetched_at: "2026-12-10T23:45:16.160449+00:00"
---

# cratesio-mcp

## 出来ること

- crates.io向けのMCPサーバー。READMEはcrate検索、crate・バージョン情報、README・docs参照、Featureと依存関係の確認、逆依存、OSV.devデータベースを使った依存監査、ダウンロード統計など29ツールを掲載している。また、約46エンドポイントを扱う依存の軽いcrates.io APIクライアントライブラリとして直接利用できると説明している。

## 目的・背景

- READMEによれば、AIエージェントがRust依存パッケージを判断するための情報を提供する。依存監査はOSV.devの脆弱性データベースを照会する機能として説明されており、実監査の実行や結果の正確性は独立確認していない。

## 依存関係

- READMEはサーバーをtower-mcpで構築したと記載している。ソースビルド手順はGitとCargoを使う。完全な依存一覧や各依存のバージョン条件はここでは確認できない。

## 実行条件

- READMEはcrates.ioからのcargo install、ソースからのcargo install --path .、Docker起動、または公開HTTPインスタンスへの接続を案内している。MCPクライアント設定例としてClaude Code、Claude Desktop、Codexを記載。Rustの具体的なMSRVやOS別条件はREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- インストール例: `cargo install cratesio-mcp`。Claude CodeとCodexのCLI設定を登録する例: `cratesio-mcp plugin install --provider both`。公開ホストを使う場合の例: `cratesio-mcp plugin install --provider both --mode hosted`。READMEはproviderの指定が必要と説明している。これらは文書記載の手順であり、実行・動作確認はしていない。

## 変更履歴

- 2026-12-10: 初回登録

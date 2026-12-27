---
name: "IWE"
genre: "rag"
url: "https://github.com/iwe-org/iwe"
repo: "iwe-org/iwe"
license: "Apache-2.0"
stars: 1902
language: "Rust"
created: "2024-09-20"
updated: "2026-12-26"
forks: 100
open_issues: 0
commits_30d: 39
commit_cadence: "daily"
commits_90d: 98
size_kb: 11102
archived: false
flags: ["unverified"]
risk_notes: "2万ノートを1秒未満で処理するという性能はREADME内のベンチマーク記述に基づく作者側の報告で、独立検証は未確認。投稿はデータが完全にローカル保存されると述べるが、READMEではブラウザ版のサインイン時にクラウド保存・同期・公開が利用可能とされているため、全利用形態でローカルのみとは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124860518985093225"]
fetched_at: "2026-12-27T12:55:26.351348+00:00"
---

# IWE

## 出来ること

- Markdownファイルをリンクに基づく知識グラフとして扱い、CLIで検索・関連文書の取得・階層表示・検証付き編集などを行える。MCPサーバー経由でClaude Code、Codex、Gemini、Cursorなどのエージェントと接続できる。READMEによるとRust製で、データベースなしでローカル実行する。

## 目的・背景

- プロジェクトの決定事項、仕様、計画などをMarkdownに保ち、エージェントが必要な情報を検索して参照・更新できるようにする。READMEは2万ノートのグラフ構築がノートPCで1秒未満だったとするベンチマークを掲載しているが、これは作者側の報告で、独立した再現確認はない。

## 依存関係

- READMEに記載された導入方法はHomebrew、npm、Cargo。MCP接続は`iwec`を実行する設定例があり、`npx`経由で`@iwe-org/mcp`を取得する方法も示されている。

## 実行条件

- CLIはローカルのMarkdownフォルダーで利用する。READMEにはHomebrew、npm、Cargoでの導入手順がある。MacアプリはmacOS 15以降。ブラウザー版はインストール不要で、サインインは任意。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIを導入した後、ノートフォルダーで`iwe init`、`iwe find --limit 10`、`iwe tree`を実行する。MCP接続では設定に`iwec`とノートフォルダーの絶対パスを指定する。Claude CodeではREADME記載のプラグイン導入コマンドを実行し、対象プロジェクトで`/iwe:init`を使う。

## 変更履歴

- 2026-12-27: 初回登録

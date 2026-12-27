---
name: "MCP Reddit Server"
genre: "mcp-server"
url: "https://github.com/adhikasp/mcp-reddit"
repo: "adhikasp/mcp-reddit"
license: "MIT"
stars: 450
language: "Python"
created: "2024-12-20"
updated: "2025-05-11"
forks: 55
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23
archived: false
flags: ["unverified"]
risk_notes: "投稿者はMuseとの連携、無料利用、評価の収集や広告フィルタリングを述べていますが、このREADMEでは確認できません。READMEに記載された利用例はVictoria 3 subredditのhotスレッド取得です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/777iiikk/status/2132003253676126365"]
fetched_at: "2026-12-27T04:10:55.338757+00:00"
---

# MCP Reddit Server

## 出来ること

- READMEによると、任意のsubredditからhotスレッドを取得でき、コメントを含む投稿内容を取得できます。テキスト、リンク、ギャラリー形式の投稿に対応すると記載されています。

## 目的・背景

- Redditのコンテンツを取得・分析するためのModel Context Protocol（MCP）サーバーです。

## 依存関係

- 手動設定例では `uvx` を起動コマンドに使い、GitHubリポジトリから `mcp-reddit` を実行します。

## 実行条件

- READMEにはClaude Desktop向けSmitheryインストール例と、`mcp-client-cli` を使った利用例があります。別のMCPクライアントでの設定条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手動設定では、MCPクライアントの設定に `reddit` サーバーとして `command: uvx`、`args: ["--from", "git+https://github.com/adhikasp/mcp-reddit.git", "mcp-reddit"]` を登録します。READMEの利用例では `fetch_hot_threads` に `subreddit: victoria3` を渡しています。

## 変更履歴

- 2026-12-27: 初回登録

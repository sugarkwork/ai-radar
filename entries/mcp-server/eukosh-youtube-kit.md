---
name: "youtube-kit"
genre: "mcp-server"
url: "https://github.com/eukosh/youtube-kit"
repo: "eukosh/youtube-kit"
license: "MIT"
stars: 8
language: "Python"
created: "2026-08-21"
updated: "2026-11-22"
forks: 0
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 46
size_kb: 3292
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/CY160909/status/2124525359068553692"]
fetched_at: "2026-11-23T12:45:31.123162+00:00"
---

# youtube-kit

> 出典の確認日時: 2026-11-23 12:44 UTC ～ 2026-11-23 12:45 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- YouTube CLI「ytk」とMCPサーバーを提供。READMEによると、チャンネル分析、字幕取得、動画の取得・アップロード・メタデータ編集、コメントの確認・返信・モデレーション、プレイリスト操作、チャンネル情報、検索などを扱う。対応範囲として、ローカライズ、ライブ配信、チャンネルメンバーシップは対象外と記載されている。

## 目的・背景

- READMEでは、Claude Code、Codex、Cursor、Claude Desktop、ChatGPTなどのエージェントと人間が、チャンネル向け操作をCLIまたはMCP経由で行う用途として説明されている。Google Cloudのクォータはプロジェクト単位であるため、利用者自身のGoogle Cloudクライアントを使う設計としている。

## 依存関係

- README記載の導入方法は`uv tool install youtube-kit`。認証にはGoogleアカウントとYouTubeチャンネルが必要。利用する操作に応じてYouTube Data API v3、YouTube Analytics API、YouTube Reporting APIをGoogle Cloudプロジェクトで有効化する。公開データの取得はAPIキーでも可能と記載されている。

## 実行条件

- CLIは`ytk`、MCPサーバーは`ytk mcp`で起動する。MCPクライアントからは例として`uvx youtube-kit mcp`を指定する。チャンネル操作には`ytk auth login`によるGoogle認証と、利用者自身のGoogle Cloud OAuthクライアント設定が必要。公開データの取得のみならAPIキーを環境変数`YOUTUBE_API_KEY`に設定する方法もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は`uv tool install youtube-kit`の後に`ytk auth login`を実行し、Google Cloudの設定とチャンネル選択を行う。例として`ytk analytics --by video --since 90d --limit 5`で動画別分析を取得できる。MCP利用では、クライアントに`uvx youtube-kit mcp`を登録する。

## 変更履歴

- 2026-12-05: 初回登録

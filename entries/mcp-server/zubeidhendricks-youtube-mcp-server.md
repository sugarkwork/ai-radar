---
name: "YouTube MCP Server"
genre: "mcp-server"
url: "https://github.com/ZubeidHendricks/youtube-mcp-server"
repo: "ZubeidHendricks/youtube-mcp-server"
license: "MIT"
stars: 638
language: "TypeScript"
created: "2024-12-29"
updated: "2026-08-08"
forks: 154
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 409
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べる「最新動画の取得」や字幕取得を使った冒頭分析は、投稿者の構成説明であり、このリポジトリ単体での実用性は未確認。READMEには字幕取得ツールと言語パラメータの記載があるが、対応言語の一覧は確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NikiKovalenko/status/2130812178018054201"]
fetched_at: "2026-12-28T08:38:54.550299+00:00"
---

# YouTube MCP Server

## 出来ること

- READMEではMCPサーバーがYouTube動画の検索・詳細取得・字幕取得、チャンネル検索・情報取得・動画一覧、プレイリスト情報・項目取得の10ツールを提供すると説明している。チャンネル検索には登録者数や最新投稿時期などのフィルターがある。

## 目的・背景

- READMEは、AI言語モデルが標準化されたインターフェースを通じてYouTubeコンテンツを扱えるようにするMCPサーバーと説明している。投稿者は自身のコンテンツ制作チーム構成で、ニッチ分野のチャンネル探索と最新動画取得に使うと述べている。

## 依存関係

- README記載のセットアップではNode.jsのnpmまたはnpxでパッケージを導入し、YouTube Data APIキーを少なくとも1つ設定する。

## 実行条件

- READMEにはClaude Desktop向けのnpmまたはnpx設定例と、VS Code向けのインストール案内がある。字幕言語は任意のlanguageパラメータまたはYOUTUBE_TRANSCRIPT_LANGで指定でき、既定値はenと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Desktop向け手順に従い、npm install -g zubeid-youtube-mcp-serverで導入し、Claude Desktop設定のmcpServersにサーバーコマンドとYOUTUBE_API_KEYを設定する。npxを使う設定例も掲載されている。

## 変更履歴

- 2026-12-28: 初回登録

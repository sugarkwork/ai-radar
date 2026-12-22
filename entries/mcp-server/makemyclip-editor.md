---
name: "MakeMyClip Editor"
genre: "mcp-server"
url: "https://github.com/MakeMyClip/editor"
repo: "MakeMyClip/editor"
license: "MIT"
stars: 136
language: "TypeScript"
created: "2026-05-26"
updated: "2026-12-22"
forks: 39
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8420
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:29:37.998859+00:00"
---

# MakeMyClip Editor

## 出来ること

- READMEでは、動画の無音区間や繰り返したテイクの編集、ローカル音声認識による文字起こし、字幕作成、縦横比の変更、動画書き出しなどを説明しています。Claude Codeのskill、MCP server、CLI、ブラウザーUIから利用できます。READMEによる機能説明であり、ここでは実機での動作を確認していません。

## 目的・背景

- AIエージェントから操作できる動画編集ツールとして説明されています。READMEでは、処理は利用者のマシン上で行い、クラウドへの動画アップロード、アカウント、APIキー、テレメトリー、生成AIを必要としないとしています。

## 依存関係

- READMEはFFmpegと、ローカル文字起こし用のwhisper.cppに言及しています。Claude Code skill、CLI、MCP serverなど利用形態ごとの詳細な依存条件はREADMEの該当箇所を参照してください。

## 実行条件

- READMEのAntigravity手順ではNode 24以降が必要とされています。Claude Desktop extensionの手順ではFFmpegを先にインストールするよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIの場合、`npm i -g @makemyclip/editor` の後に `clip --help` を実行します。Claude Code skillの場合は `npx skills add MakeMyClip/editor`。READMEには、CLIから `clip timeline silence` で無音編集、`clip timeline captions` で字幕作成を行う例もあります。

## 変更履歴

- 2026-12-22: 初回登録

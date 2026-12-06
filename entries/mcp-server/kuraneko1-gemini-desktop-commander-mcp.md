---
name: "Gemini Desktop Commander MCP 認証プロキシ"
genre: "mcp-server"
url: "https://github.com/kuraneko1/gemini-desktop-commander-mcp"
repo: "kuraneko1/gemini-desktop-commander-mcp"
license: "MIT"
flags: ["prompt-injection", "unverified"]
risk_notes: "READMEはAIエージェントにFOR_AI.mdを先に読み、手順に「正確に従う」よう指示している。外部資料内のAI向け指示として記録。 実用時の動作と再現性は独立に確認していない。投稿者はLinuxのみ実機確認したと述べ、READMEはLinux・macOS・WindowsをCI検証済みと記載している。"
stars: 90
forks: 6
open_issues: 2
size_kb: 345
language: "Python"
created: "2026-12-05"
updated: "2026-12-05"
archived: false
commits_30d: 27
commits_90d: 27
commit_cadence: "daily"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/_ryu15_/status/2129376342928212327"]
fetched_at: "2026-12-06T05:37:29.171178+00:00"
---

# Gemini Desktop Commander MCP 認証プロキシ

## 出来ること

- READMEによると、自宅マシン上のDesktop CommanderをGeminiのカスタムMCPアプリとして接続する。Desktop Commanderはファイル操作・ターミナル実行を提供し、Python標準ライブラリのみを使うOAuthプロキシを介して接続する構成。投稿者は、自宅PCをGeminiのWeb版・アプリ版から操作できると説明している。

## 目的・背景

- Gemini接続に必要なOAuth 2.0認証をPython製プロキシで代行し、Tailscale Funnelで公開する構成。投稿者は、agyの使用量を消費せずWeb版の枠を使えるMCPツールとして紹介している。これは投稿者の説明であり、利用条件や枠の扱いはここでは独立確認していない。

## 依存関係

- README記載の前提はNode.js 22.12以降（npx）、Python 3.9以降、Tailscaleアカウント。Gemini側でカスタムアプリを登録する。

## 実行条件

- READMEはLinux・macOS・Windowsを対象とし、3OSともCI検証済みと記載。Tailscale Funnelでホストを公開し、Geminiの「カスタムアプリ」にMCP URLを登録してowner_codeで承認する。READMEにはDesktop Commanderとsupergatewayを127.0.0.1のみにbindする構成も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイックスタートは、Tailscaleの導入・公開ホスト名の確認、リポジトリ取得、OS別のサービス起動、owner_code確認、Tailscale Funnel公開、疎通テスト、Geminiのカスタムアプリ登録と承認の順。投稿者は手順が複雑で、Linuxのみ実機確認したと述べている。

## 変更履歴

- 2026-12-06: 初回登録

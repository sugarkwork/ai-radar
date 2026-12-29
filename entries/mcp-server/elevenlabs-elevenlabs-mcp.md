---
name: "elevenlabs-mcp"
genre: "mcp-server"
url: "https://github.com/elevenlabs/elevenlabs-mcp"
repo: "elevenlabs/elevenlabs-mcp"
license: "MIT"
stars: 1570
language: "Python"
created: "2025-03-14"
updated: "2026-08-20"
forks: 279
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 640
archived: true
flags: ["unverified"]
risk_notes: "READMEはこのローカルサーバーを非推奨としており、現在は積極的に保守されていないと記載。利用者が必要な機能・実行条件を満たすかは未確認。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/falconhere1/status/2130698247207276569"]
fetched_at: "2026-12-29T02:49:12.246580+00:00"
---

# elevenlabs-mcp

## 出来ること

- READMEでは、MCPクライアントからElevenLabsのText to Speechおよび音声処理APIを利用でき、音声生成、音声クローン、音声の文字起こしなどを行えると説明されている。音声APIの利用にはElevenLabsクレジットが必要と記載されている。

## 目的・背景

- ElevenLabs公式のローカルMCPサーバーとして、Claude Desktop、Cursor、WindsurfなどのMCPクライアントからElevenLabs APIを利用するためのリポジトリ。READMEはローカル版を非推奨とし、インストール不要のホスト型MCPサーバーを案内している。

## 依存関係

- READMEのClaude Desktop手順ではPythonパッケージマネージャーuvを使い、`uvx elevenlabs-mcp`で起動する。別クライアント向けの例では`pip install elevenlabs-mcp`を使用。ElevenLabs APIキーが必要。

## 実行条件

- READMEの設定例はClaude DesktopのMCPサーバー設定に`uvx`とAPIキーを指定する。WindowsではClaude DesktopのDeveloper Modeを有効にする必要があると記載。利用にはElevenLabsクレジットが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のClaude Desktop手順: 1) ElevenLabsでAPIキーを取得する。2) `uv`をインストールする。3) Claude DesktopのSettings > Developer > Edit Configから`claude_desktop_config.json`を開き、`mcpServers`に`ElevenLabs`として`command: uvx`、`args: ["elevenlabs-mcp"]`、環境変数`ELEVENLABS_API_KEY`を設定する。WindowsではDeveloper Modeを有効にする。

## 変更履歴

- 2026-12-29: 初回登録

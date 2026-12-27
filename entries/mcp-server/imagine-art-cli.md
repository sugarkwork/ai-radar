---
name: "ImagineArt CLI"
genre: "mcp-server"
url: "https://github.com/imagine-art/cli"
repo: "imagine-art/cli"
license: "MIT"
stars: 87
language: "Shell"
created: "2026-12-07"
updated: "2026-12-26"
forks: 13
open_issues: 1
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 442
archived: false
flags: ["unverified"]
risk_notes: "生成にはImagineArtアカウントのクレジットを使うとREADMEにありますが、料金・利用上限・クレジット条件の詳細は確認できていません。README記載の手順と機能は独立実行で検証していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TheArthiAI/status/2131561992477688237"]
fetched_at: "2026-12-27T13:49:46.093631+00:00"
---

# ImagineArt CLI

## 出来ること

- ターミナルからImagineArtの画像・動画・音楽生成を実行できます。Claude Code、Cursor、CodexなどのAIアプリにImagineArt MCPサーバーを接続するセットアップ機能もREADMEに記載されています。

## 目的・背景

- ImagineArtのコマンドラインツールとして、生成コマンドとAIアプリへのMCPサーバー追加を提供するとREADMEで説明されています。

## 依存関係

- npm版はNode.js 20以降が必要です。グローバルインストールにはnpmを使います。

## 実行条件

- READMEにはmacOS、Linux、Windows向けのnpm導入手順があり、macOS/Linux向けにはHomebrewとインストールスクリプトも記載されています。利用にはImagineArtアカウントでのサインインが必要で、生成にはアカウントのクレジットを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は `npm install -g @imagineartofficial/mcp`、`imagine login`、`imagine image "a red bicycle on a beach at dawn"` です。AIアプリへの接続は `imagine install` で設定できます。

## 変更履歴

- 2026-12-27: 初回登録

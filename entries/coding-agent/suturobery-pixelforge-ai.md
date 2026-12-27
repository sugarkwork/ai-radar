---
name: "PixelForge AI"
genre: "coding-agent"
url: "https://github.com/Suturobery/pixelforge-ai"
repo: "Suturobery/pixelforge-ai"
license: "AGPL-3.0"
stars: 54
language: "TypeScript"
created: "2026-11-25"
updated: "2026-12-18"
forks: 8
open_issues: 0
commits_30d: 43
commit_cadence: "daily"
commits_90d: 100
size_kb: 46068
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/dextune/status/2131403381457535280"]
fetched_at: "2026-12-27T16:00:08.031390+00:00"
---

# PixelForge AI

## 出来ること

- READMEでは、レイヤー・パレット・Undo履歴を共有するピクセルアート制作、アニメーション、タイルセット、VFX、PNG/GIF/WebM等の書き出しを説明しています。Cursor、Claude Code、Codex、Windsurf、AntigravityなどのIDEエージェントをローカルMCP経由で接続し、キャンバス上で操作させる機能も記載されています。これらはREADMEに記載された機能で、独立した実機検証はしていません。

## 目的・背景

- READMEは、既存のIDEエージェントとローカルのピクセルアート制作環境をつなぎ、手作業とエージェント操作を同じキャンバス上で行う制作スタジオとして紹介しています。

## 依存関係

- README記載の導入手順では、対応IDEエージェントの既存サブスクリプションを利用し、アプリの設定から接続します。配布ビルドはスタジオとローカルMCP sidecarを同梱し、ターミナルやAPIキーは不要と説明されています。ソースからのビルドに必要な依存関係は、提供されたREADME本文の範囲では確認できません。

## 実行条件

- READMEによると、GitHub ReleasesからWindows（.exe）、macOS（arm64.dmg / .zip）、Linux（.AppImage）向けデスクトップ版を入手できます。IDE接続先としてCursor、Claude Code、Codex、Windsurf、Antigravityを案内しています。配布ビルドは未署名で、初回起動時にOSの警告が表示される場合があると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesからデスクトップアプリを入手して起動します。
2. Settings → AI Connectionで利用するIDEの「Connect」を押し、IDEを一度再読み込みまたは再起動します。
3. IDEエージェントにキャンバス上での作業を指示します。

手順と対応IDEはREADMEの記載に基づきます。

## 変更履歴

- 2026-12-27: 初回登録

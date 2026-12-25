---
name: "Alma"
genre: "coding-agent"
url: "https://github.com/yetone/alma"
repo: "yetone/alma"
license: "MIT"
stars: 3428
language: "Go"
created: "2026-12-24"
updated: "2026-12-25"
forks: 556
open_issues: 88
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 403704
archived: false
flags: ["unverified"]
risk_notes: "元投稿ではiOS・Android対応と説明されている。READMEはiPhoneとAndroidを挙げ、iPhone版はTestFlight betaと記載。対応状況の詳細はREADMEの範囲で確認。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2136295878394552586"]
fetched_at: "2026-12-25T11:29:11.683161+00:00"
---

# Alma

## 出来ること

- Claude Code、Codex、pi agentをチャットとして表示し、どのエージェントが応答を必要としているかを知らせる。デスクトップまたはスマートフォンから応答できる。独自エージェント、主要モデルプロバイダー、Skills、MCP、内蔵ブラウザー、ローカルメモリーも備えるとREADMEに記載。

## 目的・背景

- デスクトップ上のエージェント作業をスマートフォンから続けられるようにし、複数のエージェントとのやり取りを一つのGUIで扱う。

## 依存関係

- ビルド要件としてGo（バージョンはdesktop-native/go.mod参照）、Node.js 22以上、pnpm 10をREADMEが指定。

## 実行条件

- README記載の対応環境はmacOS、Windows、Linux、iPhone、Android。iPhone版はTestFlight beta。ダウンロード済みインストーラーやモバイル版を使う場合、READMEはビルド不要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ビルドせず使う場合はREADME記載のalma.nowのDownloadから、macOS・Windows・Linux用インストーラー、Android APK、またはiPhoneのTestFlight betaを入手する。ソースからビルドする場合は `pnpm install`、`pnpm build:server` を実行し、`cd desktop-native && go run .` でデスクトップアプリを起動する。

## 変更履歴

- 2026-12-25: 初回登録

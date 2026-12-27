---
name: "Paperbat"
genre: "mcp-server"
url: "https://github.com/TargetZero1/paperbat"
repo: "TargetZero1/paperbat"
license: "MIT"
stars: 968
language: "Rust"
created: "2026-12-09"
updated: "2026-12-27"
forks: 73
open_issues: 7
commits_30d: 58
commit_cadence: "daily"
commits_90d: 58
size_kb: 9211
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はMCPが22ツールと述べる一方、READMEは23-tool MCP serverと記載。READMEのスクリーンショット説明には38-tool directoryともあり、数の対象範囲は不明。 投稿はMCPを22ツールと記載していますが、READMEは23-tool MCP serverと記載しています。README内にも38-tool directoryという記載があり、対象範囲の違いは確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2131418171831652858"]
fetched_at: "2026-12-27T15:49:23.819977+00:00"
---

# Paperbat

## 出来ること

- READMEによると、MCPサーバーを含むPaperbatはPDFの編集、OCR、署名、フォーム入力、暗号化、メタデータ除去、墨消し、Word・Markdown・HTML・PNG/JPEGへのエクスポートなどを提供します。作者はこれらをローカルで実行でき、クラウドへのアップロードやアカウントが不要と説明しています。MCPツール数はREADMEで23、投稿で22と食い違っています。

## 目的・背景

- 作者は、日常的なPDF作業をオフラインで扱えるようにする目的でPaperbatを開発したと説明しています。

## 依存関係

- READMEはデスクトップアプリをTauri 2とLeptos WASM、PDF描画をhayroと説明しています。OCRはTesseract、Windows標準OCR、またはRust製ocrs/rtenを利用する選択肢が記載されています。

## 実行条件

- READMEはWindows向けインストーラー・ポータブル版・CLI/MCPサーバー、Linux向けAppImage・deb・CLI/MCPサーバーを案内しています。Linux AppImageはUbuntu 22.04以降、GLIBC 2.35互換と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のWindows Scoop手順は `scoop bucket add paperbat https://github.com/TargetZero1/paperbat` に続けて `scoop install paperbat/paperbat` です。LinuxではGitHub Releasesからバイナリを取得する案内があります。

## 変更履歴

- 2026-12-27: 初回登録

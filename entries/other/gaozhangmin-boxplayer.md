---
name: "BoxPlayer"
genre: "other"
url: "https://github.com/gaozhangmin/boxplayer"
repo: "gaozhangmin/boxplayer"
license: "GPL-3.0"
stars: 8302
language: "TypeScript"
created: "2023-02-23"
updated: "2026-12-22"
forks: 524
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 382312
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/bkdgiffug/status/2122797676420857988"]
fetched_at: "2026-12-23T06:22:26.509557+00:00"
---

# BoxPlayer

## 出来ること

- 公式READMEによると、ローカルフォルダ、各種クラウドドライブ、SMB・NFS・WebDAV・AList、Emby・Jellyfin・Plexなどのメディアサーバーをまとめて閲覧できます。動画の再生、メディアライブラリのスキャン、音楽やEPUB・PDFの閲覧にも対応すると説明されています。クライアントごとに利用可能なソース、形式、機能は異なります。

## 目的・背景

- READMEは、ハードディスク、クラウドドライブ、NAS、メディアサーバーのコンテンツを一つのメディアライブラリにまとめ、PC・スマートフォン・タブレット・テレビで利用する構想を掲げています。投稿文はテレビ大画面向けの選択肢として紹介していますが、利便性の評価は投稿者の表現です。

## 依存関係

- Tauriデスクトップ開発版について、Node.js 22.12以降、pnpm 10.32.1、`@types/bun`と一致するバージョンのBun、Rust、およびOSに応じたTauri開発依存関係が必要とREADMEに記載されています。

## 実行条件

- READMEに記載されたTauriデスクトップ開発版の手順は、`tauri-app`へ移動し、`pnpm --ignore-workspace install --frozen-lockfile`を実行してから`pnpm tauri dev`を実行することです。正式版はWindows 10/11、Linux、macOS向けのインストールパッケージがあるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用開始は、ファイル画面でローカルフォルダを追加するか、クラウドドライブへログインするか、メディアサーバーへ接続します。動画を直接開くか、映画・シリーズのディレクトリをスキャンしてメディアライブラリを作成します。Tauri開発版を起動する場合は、依存関係を準備したうえで`cd tauri-app`、`pnpm --ignore-workspace install --frozen-lockfile`、`pnpm tauri dev`の順に実行します。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Website Downloader"
genre: "other"
url: "https://github.com/AhmadIbrahiim/Website-downloader"
repo: "AhmadIbrahiim/Website-downloader"
license: "MIT"
stars: 6726
language: "HTML"
created: "2019-10-26"
updated: "2026-08-12"
forks: 1488
open_issues: 29
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4251
archived: false
flags: ["unverified"]
risk_notes: "READMEではNode.js 16以降とPATH上のwgetが必要とされる。READMEの任意設定にはダウンロード容量上限とタイムアウトが記載されているが、対象サイトでの取得範囲やオフライン表示の再現性は独立確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2125567085355118877"]
fetched_at: "2026-12-28T20:57:57.281618+00:00"
---

# Website Downloader

## 出来ること

- READMEの説明では、wgetとarchiverを使ってWebサイトのソースとアセットを取得・圧縮し、socket channel経由で利用者に返す。記載されたwgetオプションは再帰取得、リンクの相対パス化、拡張子調整、表示に必要なCSSや画像の取得、親ディレクトリへの遡上制限。

## 目的・背景

- サイトのソースやアセットを取得し、オフライン閲覧向けにリンクを変換する用途がREADMEに示されている。

## 依存関係

- READMEによると、Node.js 16以降、PATH上のwgetが必要。アプリはwgetを起動し、archiverで圧縮すると説明されている。

## 実行条件

- README記載の手順は、リポジトリをcloneし、プロジェクトディレクトリでnpm install、続いてnpm startを実行する。任意設定としてPORT（既定3000）、DOWNLOAD_QUOTA（既定100m）、DOWNLOAD_TIMEOUT_MS（既定300000）が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/AhmadIbrahiim/Website-downloader.git` → `cd Website-downloader` → `npm install` → `npm start`。Node.js 16以降とPATH上のwgetが必要。

## 変更履歴

- 2026-12-28: 初回登録

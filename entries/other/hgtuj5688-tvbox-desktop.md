---
name: "TVBox Desktop"
genre: "other"
url: "https://github.com/hgtuj5688/tvbox-desktop"
repo: "hgtuj5688/tvbox-desktop"
license: "MIT"
stars: 1818
language: "TypeScript"
created: "2026-09-27"
updated: "2026-12-12"
forks: 211
open_issues: 16
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 5919
archived: false
flags: ["unverified"]
risk_notes: "公開ソースの稼働状況や再生可能性、記載された動作・自検結果は独立確認していない。配布元や各ソースの継続性も未確認。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/fhwofjow51260/status/2121940843577905398"]
fetched_at: "2026-12-18T23:16:49.380693+00:00"
---

# TVBox Desktop

## 出来ること

- READMEでは、Windows向けのTVBox設定対応クライアントとして、設定源の管理、複数サイトの検索とカテゴリ閲覧、詳細・選集、内蔵プレーヤー、外部プレーヤー起動、m3u/txt形式のライブ配信、收藏と視聴履歴を説明している。これらはREADME記載の機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEによると、Android TVBoxの設定・購読形式を使い、デスクトップ向けの操作で映像集約を利用するWindowsアプリ。

## 依存関係

- README記載の技術構成は Electron 44、React 19、TypeScript 7、Vite 7、zustand、ArtPlayer、hls.js。

## 実行条件

- README記載の配布対象はWindows x64。開発実行にはNode.js/npm環境が必要で、初回に `npm install`、続けて `npm run dev` を実行する。Electronバイナリ取得に失敗した場合のPowerShell手順や、Windows向けビルド時にミラーを指定する手順もREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布版は公式ReleasesからインストーラーまたはZIPを取得する。開発実行は `npm install` の後に `npm run dev`。設定は既存のTVBox購読URLを使うか、READMEのB形式JSON例を参考に作成する。

## 変更履歴

- 2026-12-18: 初回登録

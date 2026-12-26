---
name: "Streambert"
genre: "other"
url: "https://github.com/truelockmc/streambert"
repo: "truelockmc/streambert"
license: "GPL-3.0"
stars: 7673
language: "JavaScript"
created: "2026-02-17"
updated: "2026-12-13"
forks: 769
open_issues: 47
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 13
size_kb: 102612
archived: false
flags: ["unverified"]
risk_notes: "READMEは作者による機能説明であり、独立した動作検証は未実施。配信元や第三者サイトの安全性・合法性は確認していない。READMEは教育・個人利用向けとし、利用者がアクセス権と適用法令を確認するよう記載している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2124123465590747380"]
fetched_at: "2026-12-26T13:09:35.089763+00:00"
---

# Streambert

## 出来ること

- 映画、TVシリーズ、アニメの検索・ストリーミング、字幕の取得と管理、動画のダウンロード、視聴履歴やライブラリの管理を備えるとREADMEは説明しています。配信は外部ホスト／アグリゲーターのストリームを利用し、映画・TVの画像や情報、検索、ホーム画面の情報にはTMDBを使うとの記載があります。アニメのメタデータはAniList、メディアファイルはAllManga.toから取得すると説明されています。

## 目的・背景

- READMEは、映画・TVシリーズ・アニメを検索・視聴・ダウンロードするクロスプラットフォームのElectronデスクトップアプリと説明しています。作者は広告・トラッカーなしを掲げていますが、README自身が配信元や更新取得時にGitHubがデータを収集する可能性、内蔵ブロック機能が完全ではないことを記載しています。

## 依存関係

- READMEに記載された要件は、ソースから導入する場合のNode.js 22.12.0以上、無料のTMDB API Read Access Tokenです。ダウンロード機能にはvid-dl-cli-onlyとffmpegが必要とされています。

## 実行条件

- READMEはWindows、macOS、Linux向けの配布物を案内しています。Linuxは.deb、.pacman、.AppImage、Windowsはセットアップ.exe、macOSはuniversal.dmgを掲載。ソースからビルドする場合はNode.js 22.12.0以上が必要と記載されています。初回起動時にTMDB APIキーを入力し、ダウンロード利用時はvid-dl-cli-onlyとffmpegを用意する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布版を使う場合はREADMEのReleasesリンクから利用OS向けの配布物を取得して起動し、初回起動時にTMDB API Read Access Tokenを入力します。ダウンロード機能を使う場合はvid-dl-cli-onlyとffmpegも用意します。ソースからの場合、READMEの手順は`npm install`後にOS向けの`npm run dist:*`コマンドを実行する流れです。

## 変更履歴

- 2026-12-26: 初回登録

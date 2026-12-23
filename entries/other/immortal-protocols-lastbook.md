---
name: "Lastbook"
genre: "other"
url: "https://github.com/Immortal-Protocols/lastbook"
repo: "Immortal-Protocols/lastbook"
license: "MIT"
stars: 3374
language: "Python"
created: "2026-11-12"
updated: "2026-12-07"
forks: 430
open_issues: 271
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 34533
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はMac・Windows・Linuxの版を1.1.11と記載するが、提示された公式READMEの現行リリース表では各プラットフォームが1.1.27。投稿時点の版との関係は確定できない。 投稿ではMac・Windows・Linuxが1.1.11とされているが、README記載の現行版は各プラットフォーム1.1.27。投稿時点の版との関係は確認できない。投稿にあるGemma 4 26B A4B、約17 GBという記述は、提示されたREADME部分では確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Ryrenz/status/2122693500877554088"]
fetched_at: "2026-12-23T01:59:28.619042+00:00"
---

# Lastbook

## 出来ること

- 手引書・PDF、動画、オフライン百科事典（ZIM形式）、オフライン地図、短い実用ガイドを一つのPCで使うデスクトップアプリ。キーワード検索に対応し、Windowsでは意味検索も利用できる。任意のローカルAIを使うチャットは資料のページを出典として示す。ローカルAIなしでも関連ページを探せる。

## 目的・背景

- READMEは、ネット接続がない状況でも手引書、動画、百科事典、地図、実用ガイドを利用できるオフラインライブラリとして説明している。

## 依存関係

- 提示されたREADMEには、Linux版がUbuntuのGTK、WebKitGTK、メディアコーデックを使用すると記載されている。Linuxパッケージの依存関係はaptで解決する。

## 実行条件

- README記載の現行リリース対象は、macOS 14以降のApple Silicon、Windows 10以降の64-bit、Ubuntu 24.04または26.04 LTSのx86_64。Linux版はUbuntu 24.04.5のWSL2で試験したとREADMEに記載があり、ネイティブLinuxのGPU性能と他のLinuxディストリビューションは検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxではREADME記載のUbuntu版.debをダウンロードし、Ubuntu 24.04なら `sudo apt install ./Lastbook_1.1.27_amd64.deb`、Ubuntu 26.04なら `sudo apt install ./Lastbook_1.1.27_ubuntu26.04_amd64.deb` を実行して、アプリメニューから起動する。初回セットアップでライブラリの規模（Small、Medium、All）、州地図、任意のローカルAIを選び、ダウンロードを開始する。既存のライブラリフォルダーまたはpack zipも利用できる。

## 変更履歴

- 2026-12-23: 初回登録

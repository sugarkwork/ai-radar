---
name: "Instant Meshes"
genre: "3d-motion"
url: "https://github.com/wjakob/instant-meshes"
repo: "wjakob/instant-meshes"
license: "unknown"
stars: 6331
language: "C++"
created: "2015-09-14"
updated: "2022-01-03"
forks: 714
open_issues: 99
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3026
archived: false
flags: ["unverified"]
risk_notes: "README documents the workflow and build requirements; independent runtime behavior was not verified. The README does not state a license, so licensing is unknown. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2129146258573140098"]
fetched_at: "2026-12-06T06:46:09.877754+00:00"
---

# Instant Meshes

## 出来ること

- READMEは、本リポジトリに論文「Instant Field-Aligned Meshes」に基づく対話型メッシングソフトウェアが含まれると説明しています。標準的な操作は、向き場を解き、続いて位置場を解いた後にメッシュを書き出す流れです。

## 目的・背景

- 入力メッシュからフィールドを計算し、フィールドに沿ったメッシュを作成するソフトウェアとしてREADMEで紹介されています。READMEによれば、Modo 10.2以降は自動リトポロジー機能にInstant Meshesのアルゴリズムを利用しています。

## 依存関係

- Linuxの実行にはzenityが必要です。ビルドにはCMakeが必要で、READMEはMacで最近のXCode、WindowsでVisual Studio 2015、LinuxでGCCを挙げています。Linuxのビルドにはlibxrandr-dev、libxinerama-dev、libxcursor-dev、libxi-devも必要です。

## 実行条件

- READMEはIntel 64-bit向けのWindows、Mac OS X、Linuxのビルド済みバイナリを案内しています。データセットZIPを展開し、実行ファイルと同じディレクトリにdatasetsフォルダを置く必要があります。Linuxではzenityも必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 起動後、左上の「Open mesh」でデータセットを選び、最初の青いボタンで向き場、次の青いボタンで位置場を順に計算します。その後「Export mesh」が有効になります。ビルドする場合、READMEはMac/Linux向けに `git clone --recursive https://github.com/wjakob/instant-meshes`、`cd instant-meshes`、`cmake .`、`make -j 4` を案内しています。

## 変更履歴

- 2026-12-06: 初回登録

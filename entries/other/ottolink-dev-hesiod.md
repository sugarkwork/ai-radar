---
name: "Hesiod"
genre: "other"
url: "https://github.com/ottolink-dev/Hesiod"
flags: ["unverified"]
risk_notes: "READMEは「Work in progress, use at your own risk!」としています。記載された手順の実用性・再現性は独立確認していません。"
repo: "ottolink-dev/Hesiod"
stars: 349
forks: 29
open_issues: 34
size_kb: 225126
language: "C++"
created: "2023-07-07"
updated: "2026-12-22"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134113994881290616"]
fetched_at: "2026-12-22T16:05:06.030645+00:00"
---

# Hesiod

## 出来ること

- 公式READMEによると、Hesiodはデスクトップ上でノードを使ってプロシージャルな地形を生成するアプリです。

## 目的・背景

- 公式READMEは、アプリを開発中（Work in progress）と説明し、自己責任での利用を求めています。

## 依存関係

- ソースからのビルドではOSごとに依存関係が異なります。WindowsはQt 6とvcpkgの依存パッケージ、macOSはCommand Line Tools、Homebrewおよび記載のパッケージ、Linuxは記載のaptパッケージが案内されています。

## 実行条件

- READMEにはWindowsとLinux向けのスタンドアロン実行ファイルの案内があります。WindowsではZIP全体と同梱のruntime filesおよびdataフォルダを保ったまま展開し、hesiod.exeを実行します。Linuxでは展開先でchmod +x hesiod.AppImageを実行してから./hesiod.AppImageを起動します。macOSのネイティブ対応は実験的と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows/Linuxでは公式サイトのダウンロードページからStableまたはDev buildを選び、ZIP全体を展開して同梱ファイルを一緒に保ちます。Windowsはhesiod.exeを起動し、Linuxはchmod +x hesiod.AppImageの後に./hesiod.AppImageを起動します。READMEにはNixで試す手順や、各OSでソースをビルドする手順もあります。

## 変更履歴

- 2026-12-22: 初回登録

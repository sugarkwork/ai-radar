---
name: "一加平板 2 Pro / OPPO Pad 4 Pro / OnePlus Pad 3 原生运行 macOS"
genre: "other"
url: "https://github.com/yzddmr6/onepluspad-2pro-macos"
repo: "yzddmr6/onepluspad-2pro-macos"
license: "unknown"
stars: 3250
language: "C++"
created: "2026-11-29"
updated: "2026-12-27"
forks: 392
open_issues: 197
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 52073
archived: false
flags: ["unverified"]
risk_notes: "READMEの主張に対する独立検証は未実施です。インストール時に端末内の全データが消去されるとREADMEに記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2130644608346669137"]
fetched_at: "2026-12-28T12:48:09.297891+00:00"
---

# 一加平板 2 Pro / OPPO Pad 4 Pro / OnePlus Pad 3 原生运行 macOS

## 出来ること

- READMEによると、一加平板 2 Pro（OPD2413）、OPPO Pad 4 Pro（OPD2409）、OnePlus Pad 3（OPD2415）でmacOSをハードウェア上で直接起動するプロジェクトです。作者は触控、筆圧・傾き対応のペン、キーボードカバー、GPUアクセラレーション、Wi-Fi、Bluetooth、複数OSの共存を説明しています。READMEの対応表では外部ディスプレイ、Apple Account、App Store、iCloudの一部も対応とされています。これらはREADME記載の主張で、独立した動作確認結果ではありません。

## 目的・背景

- AndroidタブレットでmacOSを使い、AndroidやUbuntuとの共存も可能にすることを目的とするプロジェクトです。

## 依存関係

- 導入にはGoogle Platform-Toolsのfastbootを使えるWindows、macOSまたはLinuxのPC、USB-Cデータケーブル、Wi-Fi接続、対応タブレットが必要とREADMEに記載されています。

## 実行条件

- 対象機種は一加平板 2 Pro（OPD2413）、OPPO Pad 4 Pro（OPD2409）、OnePlus Pad 3（OPD2415）。256 GBまたは512 GBストレージと、ロック解除済みBootloaderが必要です。README記載のインストール手順は、Release添付のinstaller.imgを用いてfastbootモードから起動し、タブレット上でレイアウト・アカウント・ネットワークを設定してインストールするものです。インストールは端末の全データを消去すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対応タブレットのBootloaderを解除し、データをバックアップする。2. PCにGoogle Platform-Toolsを用意し、最新Releaseのinstaller.imgを取得する。3. タブレットをfastbootモードでUSB接続し、`fastboot -s DEVICE_SERIAL boot installer.img`を実行する（DEVICE_SERIALは`fastboot devices`の表示値）。4. タブレット上でOS構成、パーティション容量、アカウント、Wi-Fiを設定し、インストールを開始する。これはREADME掲載手順の要約であり、独立検証はしていません。

## 変更履歴

- 2026-12-28: 初回登録

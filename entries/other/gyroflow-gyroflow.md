---
name: "Gyroflow"
genre: "other"
url: "https://github.com/gyroflow/gyroflow"
repo: "gyroflow/gyroflow"
stars: 9898
forks: 565
open_issues: 110
size_kb: 126037
language: "Rust"
created: "2021-11-11"
updated: "2026-12-14"
archived: false
license: "GPL-3.0"
commits_30d: 13
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2136164438495445090"]
fetched_at: "2026-12-24T20:49:40.858338+00:00"
---

# Gyroflow

## 出来ること

- ジャイロデータ（任意で加速度計データも）を使って動画を手ぶれ補正するアプリ。Betaflight blackboxログ（.bfl、.bbl、.csv）をジャイロソースとして扱える。

## 目的・背景

- カメラ内蔵または外部ソースの動きデータを使い、撮影映像を補正する。READMEでは、外部ソースの例としてBetaflight blackboxを挙げている。

## 依存関係

- READMEに記載された実行時依存関係は確認できない。

## 実行条件

- Windows、Linux、macOS、Android、iOSに対応するとREADMEに記載。Linuxでは最新のグラフィックスドライバーが必要とされ、環境によって追加パッケージが必要な場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから利用OS向けの配布物を取得して起動する。WindowsはZIPを展開してGyroflow.exeを実行、macOSはDMGを開いてアプリを配置、Linuxはtar.gzを展開して./Gyroflowを実行する。映像と対応するジャイロデータを読み込んで補正する具体的な操作手順は、提示されたREADME本文では確認できない。

## 変更履歴

- 2026-12-24: 初回登録

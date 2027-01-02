---
name: "VisiData"
genre: "other"
url: "https://github.com/saulpw/visidata"
repo: "saulpw/visidata"
stars: 9553
forks: 382
open_issues: 8
size_kb: 52080
language: "Python"
created: "2016-10-27"
updated: "2026-12-23"
archived: false
license: "GPL-3.0"
commits_30d: 23
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/shenxiankk/status/2130006174418325537"]
fetched_at: "2027-01-02T10:26:51.114906+00:00"
---

# VisiData

## 出来ること

- 端末上で表形式データを探索・整理するツール。READMEはTSV、CSV、SQLite、JSON、XLSX、HDF5などの形式に対応すると記載している。

## 目的・背景

- 端末から表形式データを探索・整理するためのインターフェースとして説明されている。

## 依存関係

- Python 3.8以上が必要。形式やデータソースによって追加のPythonモジュールが必要になる。

## 実行条件

- Linux、OS X、またはWSL上のWindowsに対応するとREADMEに記載。READMEの手順では、インストール後に `vd <input>`、または `コマンド | vd` で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある基本手順は `pip3 install visidata` でインストールし、`vd <input>` で入力ファイルを開くこと。インストールせずに試す方法として `pipx run visidata` または `uvx visidata` も記載されている。終了はCtrl+Q。

## 変更履歴

- 2027-01-02: 初回登録

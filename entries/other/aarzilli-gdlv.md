---
name: "gdlv"
genre: "other"
url: "https://github.com/aarzilli/gdlv"
repo: "aarzilli/gdlv"
license: "unknown"
stars: 1429
language: "Go"
created: "2016-08-29"
updated: "2026-12-19"
forks: 56
open_issues: 6
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 4
size_kb: 31191
archived: false
flags: ["unverified"]
risk_notes: "READMEにはライセンスの記載がなく、measured値もunknown。ライセンスは未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2133715952978301204"]
fetched_at: "2026-12-24T20:42:30.748397+00:00"
---

# gdlv

## 出来ること

- Delveのグラフィカルフロントエンド。watchpoint、ブレークポイントのヒット回数条件、core dump作成、reverse step/next/stepoutなどを備えるとREADMEに記載されています。

## 目的・背景

- DelveによるGoプログラムのデバッグをGUIから行うためのツールです。

## 依存関係

- Delveの現行版を先にインストールします。Linuxでのビルド時にはGioの依存関係が不足する場合があり、READMEにFedoraとUbuntu向けのパッケージ例があります。

## 実行条件

- Linux、Windows、macOSに対応するとREADMEに記載されています。Go 1.16以降は `go install github.com/aarzilli/gdlv@latest` で導入できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DelveをREADME記載の公式手順でインストールし、`go install github.com/aarzilli/gdlv@latest` を実行します。Linuxでビルドに失敗する場合は、README記載のディストリビューション別依存パッケージを確認してください。描画にshinyを使う場合は `go install -tags=nucular_shiny github.com/aarzilli/gdlv@latest` を実行します。

## 変更履歴

- 2026-12-24: 初回登録

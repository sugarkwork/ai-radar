---
name: "DiPlay"
genre: "other"
url: "https://github.com/shihabal3amri/DiPlay"
flags: ["unverified"]
risk_notes: "unverified。公開プレビュー0.2.23の実用性・再現性は独立未確認。作者によるとAndroid 7.0～8.1の無線接続は車両で未確認で、0.2.23も作者による車両試験は未実施。Apple認証製品ではなく、将来のiOSでの動作や車種全般の互換性は保証されない。"
repo: "shihabal3amri/DiPlay"
stars: 14900
forks: 1915
open_issues: 365
size_kb: 32228
language: "Kotlin"
created: "2026-09-24"
updated: "2026-12-22"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ruyi3699/status/2135642815723962617"]
fetched_at: "2026-12-23T10:05:44.428284+00:00"
---

# DiPlay

## 出来ること

- READMEによると、対応するBYD Android車載機でUSB有線・無線CarPlayを利用できる。無線はWi-Fi Direct、車載機のホットスポット、同一LANに対応。検証済みファームウェアではHUDへのナビ表示も提供する。

## 目的・背景

- 車載機に独立したアプリとして導入し、追加のCarPlayドングルなしで接続する方式。BYD以外のブランドはサポート対象外。

## 依存関係

- APKのインストールを許可するAndroid車載機とiPhoneが必要。基本機能にはADB不要。ダッシュボード、バッテリー、車輪速度、駐車中動画の追加機能にはADBが必要。

## 実行条件

- Android 7.0以上。Android 7.0～8.1では作者が1台で有線を確認。車載機のファームウェアによって無線動作が異なる。投影アプリは同時に1つだけ起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 停車中に対応条件を確認し、公式リリースのAPKを車載機にインストールする。無線接続では車載機のホットスポットを有効にし、iPhoneを接続する。READMEにある他の方式はWi-Fi Directまたは同一LAN。有線ではUSBを使用する。詳細はREADMEのInstall and connectを参照。

## 変更履歴

- 2026-12-23: 初回登録

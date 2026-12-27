---
name: "Marionette"
genre: "other"
url: "https://github.com/TuringSoftware/Marionette"
repo: "TuringSoftware/Marionette"
license: "GPL-3.0"
stars: 500
language: "Swift"
created: "2026-11-27"
updated: "2026-12-26"
forks: 38
open_issues: 2
commits_30d: 52
commit_cadence: "daily"
commits_90d: 78
size_kb: 3816
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131822644043661590"]
fetched_at: "2026-12-27T08:56:49.443424+00:00"
---

# Marionette

## 出来ること

- 公式READMEによると、iPhone・iPad向けのMacリモートデスクトップアプリ。Mac標準のScreen SharingプロトコルとVNCサーバーに接続でき、SSHトンネル、SFTPでのファイル操作、クリップボード共有、タッチ・トラックパッド・キーボード入力、複数ディスプレイ表示にも対応すると説明されている。

## 目的・背景

- MacのScreen Sharingサーバー向けに作られ、Apple独自プロトコルを使う。VNCサーバーは代替接続先として利用できる。機能と効果の記述はREADMEに基づくもので、ここでは独立した実機検証を示さない。

## 依存関係

- ビルドにはXcode 27.1以降（iOSプラットフォームを含む）とXcodeGenが必要。READMEのビルド手順ではScripts/bootstrap.shが固定された依存関係を取得し、OpenSSLをビルドするとされている。

## 実行条件

- アプリの実行対象はiOS・iPadOS 26以降。接続先MacではScreen Sharingを有効にする。SSHトンネルとファイル閲覧にはRemote Loginも有効にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MacでXcodeとXcodeGenを用意し、リポジトリをcloneしてcdした後、`Scripts/bootstrap.sh`を実行する。生成された`Marionette.xcodeproj`を開き、Signing & Capabilitiesでチームを選択してMarionette schemeを実行する。接続先MacではSystem Settings › General › SharingからScreen Sharingを有効にする。

## 変更履歴

- 2026-12-27: 初回登録

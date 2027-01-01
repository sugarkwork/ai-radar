---
name: "NectarLink"
genre: "other"
url: "https://github.com/offhive/nectarlink"
repo: "offhive/nectarlink"
license: "GPL-3.0"
language: "Rust"
created: "2026-10-04"
updated: "2027-01-01"
forks: 898
open_issues: 68
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 285581
archived: false
flags: ["unverified"]
risk_notes: "本文は2027-01-01時点の添付READMEに基づく。投稿の「60FPS」および「無料・オープンソース」の主張は、添付部分からは個別に確認できない。READMEにはアプリGPL-3.0-or-later、コアMPL-2.0とある一方、測定メタデータのlicenseはGPL-3.0。ライセンス範囲の詳細は添付READMEの範囲では確定できない。"
stars: 11697
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/shenxiankk/status/2126380031186276848"]
fetched_at: "2027-01-01T22:14:22.860989+00:00"
---

# NectarLink

## 出来ること

- 公式READMEは、AndroidとWindows 10 (2004以降)・Windows 11・Linux・プレビュー版macOS間で、通知、メッセージ、通話、クリップボード、ファイル、写真、画面ミラーリング、スマホアプリのウィンドウ表示を提供すると説明している。作者は自身の用途としてPhone Link、KDE Connect、LocalSendの機能をまとめることを挙げている。投稿にある60FPSの記載は、添付READMEの範囲では確認できない。

## 目的・背景

- READMEによると、作者が通知・メッセージ用のPhone Link、クリップボード用のKDE Connect、ファイル転送用のLocalSendを使い分けていた不便さから開発した。READMEはローカル優先、エンドツーエンド暗号化、アカウント・クラウド不要とも説明している。

## 依存関係

- READMEに記載された通常の利用手順では、PC版とAndroidアプリをそれぞれインストールする。Linuxのワンコマンド導入ではcurlとshを使い、対象パッケージと依存関係をインストールすると説明されている。

## 実行条件

- README記載の条件: Android 8.0以降。Windowsは64-bit Intel/AMDのWindows 10 (2004以降)またはWindows 11、ARM64はWindows 11 on ARM。Linuxはx86_64でUbuntu 24.04以降・Debian 13・Fedora 40以降、ARM64で同じ各ディストリビューション要件。macOSはプレビュー版で14.4以降。READMEは一部機能にAndroidのWireless debugging設定が必要とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PCとAndroidの両方にインストールし、PCのセットアップ画面のQRコードをスマホで読み取るか、近くのデバイス一覧から選んで6桁コードを照合する。USB接続も利用でき、その場合はPC側でadbを実行する。共有したい機能ごとに許可を設定する。一部機能にはスマホアプリ内でWireless debuggingを一度設定する。

## 変更履歴

- 2027-01-01: 初回登録

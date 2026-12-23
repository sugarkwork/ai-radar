---
name: "ZenLink"
genre: "other"
url: "https://github.com/zenvyzenshiro/zenlink"
repo: "zenvyzenshiro/zenlink"
license: "GPL-3.0"
stars: 864
language: "Rust"
created: "2026-11-03"
updated: "2026-11-20"
forks: 89
open_issues: 38
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 4673
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・性能・実機検証に関する記載は作者による説明・報告であり、独立検証ではない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2122679900544827639"]
fetched_at: "2026-12-23T02:10:54.843144+00:00"
---

# ZenLink

## 出来ること

- READMEでは、ZenLinkをWindows向けのiPhone/iPad/Android画面ミラーリングアプリと説明している。Apple DriverまたはZenLink Studioを選び、USBまたはWi-Fiで接続する。ZenLink Studioはライブ配信向けとして紹介され、AirPlay受信またはUSB経由のQuickTimeキャプチャに対応するとされる。AndroidはUSBまたはWi-Fi接続に対応し、画面・音声・マウス/キーボード操作などを提供するとREADMEに記載されている。これらの機能・性能説明は作者の記載。

## 目的・背景

- スマートフォンやタブレットの画面をWindows PC上に表示し、ライブ配信などで利用する用途をREADMEが掲げている。

## 依存関係

- READMEによると、Android接続ではGoogle公式adbを初回利用時に取得し、scrcpy公式サーバーを同梱して使用する。Apple関連の複数コンポーネントやプロトコル参照元についてもREADMEに記載がある。

## 実行条件

- READMEにはWindows向けとあり、作者が検証した環境としてWindows 11 Pro 64-bit（build 26200）を挙げている。Androidは5.0以降、AndroidのワイヤレスデバッグによるWi-Fi接続はAndroid 11以降と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順概要：アプリでApple DriverまたはZenLink Studioを選択し、USBまたはWi-Fi接続を選ぶ。ZenLink StudioのAirPlay接続では、iPhone/iPadのコントロールセンターから「画面ミラーリング」を開き、「ZenLinkStudio」を選択する。AndroidのWi-Fi接続はUSB接続から開始する方法、またはAndroid 11以降のワイヤレスデバッグでQRコードを読み取る方法が記載されている。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "AirBridge"
genre: "other"
url: "https://github.com/ShazanZaidii/AirBridge"
flags: ["unverified"]
risk_notes: "作者によると、iPhoneではバックグラウンド動作と遠隔操作に制約があり、新しい機能の多くは実機未確認。Linuxは仮想マシンでのみ試験。第三者によるセキュリティ検証は未実施。Androidの遠隔操作には強い権限を持つアクセシビリティ許可が必要。"
repo: "ShazanZaidii/AirBridge"
stars: 316
forks: 22
open_issues: 29
size_kb: 93645
language: "Swift"
created: "2026-06-23"
updated: "2026-12-24"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133544777350000663"]
fetched_at: "2026-12-25T03:58:16.059121+00:00"
---

# AirBridge

## 出来ること

- READMEによると、Android、iPhone、macOS、Windows、Linux間でクリップボード共有やファイル転送ができる。PCとAndroidでマウス・キーボードを共有でき、Android画面の表示・操作、通知や着信の処理、MacのTouch IDによるAndroidのロック解除も説明されている。対応機能はOSごとに異なる。AirWebでは未導入の相手ともブラウザ経由でファイルを交換できる。

## 目的・背景

- 異なるOSの端末間で、同一Wi-Fi上の共有機能を利用するためのオープンソースツール。作者はアカウントやクラウドを不要とし、ペアリング後の端末間通信を暗号化すると説明している。更新確認は無効化できるという。

## 依存関係

- 利用時は端末同士が通信できる同一Wi-Fiが必要。Androidでは通知とアクセシビリティへのアクセスを要求する。ビルド依存関係の詳細はREADMEに記載されていない。

## 実行条件

- README記載の最低条件はAndroid 8、Windows 10、Apple silicon搭載MacのmacOS 26.1、iOS 18。Linux向けにはx86_64とaarch64のAppImageが案内されている。WindowsとmacOSでは署名証明書に関する警告が出る場合があると作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 各端末向けの配布版をインストールする。iOSはAltStoreまたはSideloadlyを使用する。
2. 2台を同じWi-Fiに接続してAirBridgeを開く。
3. 一方の端末一覧から相手を選択する。
4. QRコードを読み取るか、両画面の数字が一致することを確認する。
5. 必要な権限をアプリの案内に沿って設定する。

## 変更履歴

- 2026-12-25: 初回登録

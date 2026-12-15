---
name: "FBT Pods"
genre: "3d-motion"
url: "https://github.com/IROHAuwu/FBTPods"
repo: "IROHAuwu/FBTPods"
license: "Apache-2.0"
stars: 112
language: "Python"
created: "2026-11-10"
updated: "2026-11-16"
forks: 14
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 6
size_kb: 12656
archived: false
flags: ["unverified"]
risk_notes: "投稿者は試作品と説明し、この用途のためにAirPodsを購入することを勧めていません。READMEでは機種ごとの対応状況に差があり、AirPods Pro 2／Pro 3は全身トラッキング未試行、AirPods 4は実験的で未テストとされています。README記載の機能・手順は独立した実機検証ではありません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/bruh_who_/status/2121646930032009343"]
fetched_at: "2026-12-15T22:44:23.600209+00:00"
---

# FBT Pods

## 出来ること

- READMEによると、AirPodsをBluetoothアダプター経由で接続し、各イヤホンのモーションセンサーからSteamVR向けの仮想トラッカーを作ります。内蔵ソルバーではヘッドセットとイヤホンから腰・膝・足を推定し、VMTを通じてSteamVRへ送ります。AirPodsは1組で1トラッカーです。2組では両すねに装着して腰と膝を推定、3組では腰も計測、4組では両太ももも計測します。5組以上ではSlimeVR Serverへ渡す構成も選べます。READMEはAirPods 3を主な対象として実機テスト済みとし、AirPods Pro第1世代はユーザー報告に基づき動作すると記載しています。

## 目的・背景

- AirPodsを脚などに装着し、専用トラッカーより精度が低いことを前提に、SteamVR向けの全身トラッキングに使う試作品です。投稿者は、この用途のためにAirPodsを購入することを勧めていません。READMEによればAirPodsに磁力計がないため方位が徐々にドリフトし、プレイ中に補正する仕組みとリセット操作があります。

## 依存関係

- AirPods（トラッカー1台につき1組）、SteamVR、ヘッドセットとコントローラー、装着用ストラップが必要です。AirPods専用のUSB Bluetoothアダプターが推奨されています。仮想トラッカードライバーVMTはアプリから導入できます。SlimeVR Serverを使う場合は別途インストールが必要です。

## 実行条件

- README記載の対応OSはWindows 10／11です。配布ZIPを展開してFBTPods.exeを起動するポータブル構成で、Pythonやインストーラーは不要とされています。Bluetooth設定、AirPodsのペアリング、VMTのインストール、SteamVRの再起動、トラッキング開始後の校正が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesから最新のFBT_Pods_v….zipをダウンロードし、フォルダー全体を展開します。
2. FBTPods.exeを起動します。
3. OverviewでBluetoothの「Set up Bluetooth」を実行します。USBアダプターを使う場合は、抜き差しして認識させます。READMEによるとWindowsの管理者許可が一度必要です。
4. AirPodsのケースを開け、背面ボタンを白点滅まで長押ししてから「Pair」で検索・ペアリングし、各イヤホンの装着位置を選びます。
5. Virtual trackersの「Install」でVMTを導入し、SteamVRを一度再起動します。
6. ヘッドセットを装着して「Start tracking」を押し、校正ウィザードを実行します。

## 変更履歴

- 2026-12-15: 初回登録

---
name: "PhoneCam"
genre: "other"
url: "https://github.com/arpit081/phonecam"
flags: ["unverified"]
risk_notes: "リポジトリAPI上のライセンスはunknownで、READMEにもライセンス条件の記載がない。Linux版は実験的でダウンロード提供なし。 GitHub APIでライセンスを確認できていません。"
repo: "arpit081/phonecam"
stars: 19
forks: 2
open_issues: 0
size_kb: 1916
language: "Kotlin"
created: "2026-12-22"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2135735426316919232"]
fetched_at: "2026-12-24T04:03:18.010770+00:00"
---

# PhoneCam

## 出来ること

- 公式READMEによると、Androidスマートフォンのカメラ映像をUSBまたはWi-FiでPCへ送り、ビデオアプリで通常のカメラとして選択できる。READMEは最大4K・最大120 fps（端末が対応する場合）、ロック中の動作、スマートフォンのマイク利用、スマートフォン側への録画、書類映像を補正するDesk modeを機能として挙げている。実機での独立検証は行っていない。

## 目的・背景

- 古いAndroid端末などをPC用ウェブカメラとして利用するためのツール。アカウント不要とREADMEに記載されている。

## 依存関係

- カメラ映像の利用にはAndroidアプリとWindowsアプリが必要。スマートフォンのマイクを使う場合は、Windows用のVB-CABLEドライバーを別途インストールする手順がREADMEに記載されている。

## 実行条件

- README記載の配布物はAndroid 10以降および64-bit Windows向け。USB接続にはスマートフォンでUSB debuggingを有効にする。Wi-Fi接続ではPCとスマートフォンを同じネットワークに接続し、PCに表示されたQRコードをスマートフォンアプリで読み取る。映像アプリは64-bit版が必要で、Windows Cameraアプリと32-bitアプリには表示されないとREADMEにある。Wi-Fiが画面ロック後に停止する端末では、スマートフォンアプリの「Allow Wi-Fi while locked」を有効にする。Linux版は実験的で、ダウンロード提供はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Android端末に公式READMEからAndroidアプリを入れて起動する。2. Windowsアプリを起動する（READMEではインストール不要と説明）。3. USBの場合はUSB debuggingを有効にして接続する。Wi-Fiの場合はPCで「Pair over Wi-Fi」を選び、スマートフォンでQRコードを読み取る。4. ビデオアプリのカメラとしてPhoneCamを選択する。READMEはスマートフォンアプリとPCアプリを同時に更新するよう案内している。

## 変更履歴

- 2026-12-24: 初回登録

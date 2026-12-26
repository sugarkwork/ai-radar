---
name: "xcertplay"
genre: "other"
url: "https://github.com/shilapi/xcertplay"
repo: "shilapi/xcertplay"
license: "GPL-3.0"
stars: 1662
language: "Kotlin"
created: "2026-09-12"
updated: "2026-11-21"
forks: 244
open_issues: 26
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 55
size_kb: 37829
archived: false
flags: ["unverified"]
risk_notes: "CarPlay UltraのプロトコルスタックはREADMEで未テスト・未完成とされている。Remote MFi認証はBAA認証のみテスト済み。READMEに記載された車載機・端末でのテスト報告は作者によるもので、独立検証ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ruyi3699/status/2124026774564614569"]
fetched_at: "2026-12-26T09:42:22.180480+00:00"
---

# xcertplay

## 出来ること

- Android／Android Automotive OS向けCarPlay受信アプリ。READMEには有線・無線接続、CH341ブリッジまたは端末のI2C経由でのMFiチップ接続、ローカル証明書・秘密鍵ファイル、Remote MFi認証、Android音声チャンネルへの音声出力、動的な画面リサイズ、Web上のメイン／メーター表示、車両位置の報告が記載されている。Android 9（API 28）以降に対応。CarPlay UltraはiPhone上でプロンプトを表示できる段階だが、プロトコルスタックは未テスト・未完成とREADMEに明記されている。

## 目的・背景

- Android車載機でCarPlayを受信するためのプロジェクト。READMEでは、標準AndroidとAndroid Automotive OSの両方を対象としている。作者は車載機とスマートフォンで動作確認したと報告しているが、独立した検証結果ではない。

## 依存関係

- README記載のビルド要件はJDK 17以降、Android SDK Platform 37、Android NDK 28.2.13676358。Gradle起動時はJava 25をツールチェーンで解決すると記載。ハードウェア検証にはUSB Host／OTG対応の実機Android端末とMFiハードウェアが必要。

## 実行条件

- Android 9（API 28）以降。Android 9ではWi-Fi P2Pの5 GHzモードが使えず、LocalOnlyHotspotを利用するとREADMEに記載。MFiチップ接続方式や認証設定が必要。Webディスプレイを使う場合はAndroid端末とブラウザー端末を同一LANに接続し、READMEに示されたHTTPSアドレスを開く。対応ブラウザーは新しいChrome、Edge、Safari。H.265を再生できない場合は設定でHEVCを無効にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. iPhoneを車載機とBluetoothでペアリングする。2. CarPlay映像ストリーム開始前に設定を開き、必要な項目を設定する。3. `Save & Reconnect`を選ぶ。4. 選択した方式でMFiチップを接続する。5. 接続完了を待つ。ローカルMFiファイルを使う場合は、設定の`MFI certificate & signing target`で`Local files`を選び、Androidのファイル選択画面からDER PKCS#7証明書（`.p7b`）と対応する暗号化されていないDER PKCS#8秘密鍵（`.pk8`）を指定する。Web表示は設定で表示を有効化し、解像度を設定して再接続後、同一LAN上のブラウザーから指定アドレスを開く。

## 変更履歴

- 2026-12-26: 初回登録

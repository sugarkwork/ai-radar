---
name: "FreeTouchDeck"
genre: "other"
url: "https://github.com/DustinWatts/FreeTouchDeck"
repo: "DustinWatts/FreeTouchDeck"
license: "MIT"
stars: 725
language: "C"
created: "2020-08-27"
updated: "2024-05-22"
forks: 150
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5497
archived: false
flags: ["unverified"]
risk_notes: "READMEはArduino ESP32 core 3.xへの移行でコンパイルできない場合があると説明しています。記載された対応ハードウェア以外は動作しない可能性があり、カスタム構成は公式サポート対象外です。実機での動作は未確認です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2132434174992699444"]
fetched_at: "2026-12-26T19:05:04.718276+00:00"
---

# FreeTouchDeck

## 出来ること

- ESP32、タッチスクリーン、BLEを使ってWindows/macOS/Linuxを操作するタッチ式マクロキーパッドを構成できます。READMEでは、アプリ起動やスクリプト実行、アプリのフォーカスに応じたページ切り替えを行う別のヘルパーアプリも案内しています。

## 目的・背景

- タッチ操作できるESP32デバイスを、PC向けのマクロキーパッドとして使うプロジェクトです。READMEは安定版として0.9.17を案内し、masterブランチの最新コードは不安定な場合があると説明しています。

## 依存関係

- README記載のライブラリはAdafruit-GFX-Library、TFT_eSPI、ESP32-BLE-Keyboard、ESPAsyncWebserver、AsyncTCP、ArduinoJsonです。静電容量式タッチを使う場合はDustin Watts FT6236 Libraryも記載されています。

## 実行条件

- READMEは抵抗膜式タッチ向けにESP32 DEVKIT V1（WROOM32）とILI9488/XPT2046搭載の3.5インチ画面、静電容量式タッチ向けにESP32 TouchDownを挙げています。WebインストーラーはChrome、Edge、Operaのみ対応と記載されています。Arduino IDEで手動構築する場合はTFT_eSPIのuser_setup.h設定が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README推奨のWebインストーラーをChrome、Edge、Operaのいずれかで開き、対応するESP32ボードへ書き込みます。手動構築では、READMEが案内するインストールガイドに従い、TFT_eSPIのuser_setup.hで画面ドライバーとESP32のピン設定を選びます。新しい版へ切り替える際は異なる版のファイルを混在させず、dataフォルダーも再アップロードするよう案内されています。

## 変更履歴

- 2026-12-26: 初回登録

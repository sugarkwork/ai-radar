---
name: "Velxio"
genre: "other"
url: "https://github.com/davidmonterocrespo24/velxio"
repo: "davidmonterocrespo24/velxio"
license: "unknown"
stars: 4760
language: "TypeScript"
created: "2026-03-03"
updated: "2027-01-02"
forks: 548
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 298699
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「AVRとPicoはブラウザー内で実行、ESP32とSTM32はQEMUで実行」という方式は、提示されたREADMEでは確認できません。ライセンスはREADMEにAGPLv3と商用ライセンスの案内がありますが、APIのlicense値はunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2138963502765375584"]
fetched_at: "2027-01-02T05:07:13.456710+00:00"
---

# Velxio

## 出来ること

- Arduino C++、MicroPython、ESP-IDF、Pythonでコードを書いてコンパイルし、ブラウザー上で複数のボードと150以上の電子部品を使った回路をシミュレーションする。READMEは40ボード、5 CPUファミリーを掲げています。

## 目的・背景

- READMEでは、マルチボードエミュレーターと回路シミュレーターとして紹介されています。対応ボードにはAVR系、RP2040/RP2350やSTM32、ESP32系、Raspberry Pi Linux系が含まれると説明されています。

## 依存関係

- ブラウザー利用ではWebAssemblyとWeb Workersに対応した最新ブラウザーが必要です。セルフホスト手順はDockerイメージを使います。

## 実行条件

- Chrome、Edge、Firefox、Safariが挙げられています。自動ブラウザーテストはChromiumで実行され、READMEではChromeとEdgeをテスト済みとしています。実機への書き込みに使うWeb Serialはデスクトップ版Chrome、Edge、Operaに限られると記載されています。セルフホスト版で利用できるのはArduino、Raspberry Pi Pico、ESP32ファミリーで、STM32、Raspberry Pi Linux、ESP32-C6、パートナーボードはホステッド版のみとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDockerコマンドで `ghcr.io/davidmonterocrespo24/velxio:master` を起動し、ポート3080を公開します。データ、Arduinoライブラリ、ビルドキャッシュ用の名前付きボリュームも指定します。

## 変更履歴

- 2027-01-02: 初回登録

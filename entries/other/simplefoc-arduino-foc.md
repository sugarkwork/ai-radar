---
name: "SimpleFOClibrary (Arduino-FOC)"
genre: "other"
url: "https://github.com/simplefoc/Arduino-FOC"
repo: "simplefoc/Arduino-FOC"
license: "MIT"
stars: 3235
language: "C++"
created: "2019-03-04"
updated: "2026-10-07"
forks: 809
open_issues: 120
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 16363
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2136678119956201602"]
fetched_at: "2026-12-26T23:12:23.713925+00:00"
---

# SimpleFOClibrary (Arduino-FOC)

## 出来ること

- BLDCモーターとステッピングモーター向けに、Arduino IDEおよびPlatformIOを基盤としたクロスプラットフォームのField Oriented Control（FOC）ライブラリを提供するとREADMEは説明しています。モーター、センサー、ドライバー、マイコンの組み合わせを幅広くサポートし、ハードウェア構成の切り替えを容易にすることを目指しています。READMEにはv2.4.0の機能追加として、STM32のADC電流読み取り、ESP32の安全性最適化、複数のモーション制御・トルク制御モードなどが記載されています。

## 目的・背景

- READMEによると、FOCは効率的な制御方式ですが実装が複雑で、既存の解決策は特定のハードウェア構成やマイコンに依存するものが多いという背景から、堅牢でシンプルなArduinoライブラリを目指しています。READMEに記載された機能やサポート範囲はプロジェクト側の説明であり、個々の構成での性能や実用性は独立確認していません。

## 依存関係

- Arduino IDEまたはPlatformIOを基盤とすることがREADMEに記載されています。個別ボードで必要となる追加依存関係は、提示されたREADME範囲からは確認できません。

## 実行条件

- READMEはArduino IDEおよびPlatformIOを挙げ、AVR、STM32、ESP32、RP2040、SAMD、Teensy、Arduino mbedなどのビルド対象を示しています。利用可能なハードウェア構成やバージョン条件はボードや機能によって異なる可能性がありますが、提示されたREADME範囲では全条件を確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの記載ではArduino IDEのLibrary ManagerおよびPlatformIO Registryから導入できます。具体的な配線、設定、最小コードの手順は提示されたREADME範囲では確認できません。

## 変更履歴

- 2026-12-26: 初回登録

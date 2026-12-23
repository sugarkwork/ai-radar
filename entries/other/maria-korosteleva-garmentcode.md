---
name: "GarmentCode"
genre: "other"
url: "https://github.com/maria-korosteleva/GarmentCode"
flags: ["unverified"]
risk_notes: "ローカル実行に必要なOS・バージョン・依存パッケージの詳細は添付READMEでは不明。動作未検証。"
repo: "maria-korosteleva/GarmentCode"
stars: 578
forks: 107
open_issues: 3
size_kb: 138051
language: "Python"
created: "2023-09-13"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/heynexushq/status/2135801829636157779"]
fetched_at: "2026-12-23T22:16:50.353418+00:00"
---

# GarmentCode

## 出来ること

- PyGarmentのEdge、Panel、Component、Interfaceなどを使った衣服の型紙設計。GUIと設計・体型寸法のプリセットが提供されている。

## 目的・背景

- GarmentCode論文およびGarmentCodeDataの公式実装。衣服の構成要素をコードで設計するための研究用ツール。

## 依存関係

- PyGarmentが中核ライブラリ。身体寸法関連の実装は別リポジトリGarmentMeasurementsにある。外部パッケージの一覧はREADMEでは不明。

## 実行条件

- オンラインコンフィギュレーターはモバイル非対応とREADMEに記載。ローカル環境の要件はInstallation文書への案内を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationリンクで導入手順を確認する。Running Configuratorを参照してGUIを起動し、assets/design_paramsとassets/bodiesのプリセットを利用する。GUI初期設定はassets/design_params/default.yaml。コードで試す場合はassets/garment_programsとtest_garmentcode.pyを参照する。

## 変更履歴

- 2026-12-23: 初回登録

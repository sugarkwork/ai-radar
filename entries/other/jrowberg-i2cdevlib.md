---
name: "I2C Device Library (i2cdevlib)"
genre: "other"
url: "https://github.com/jrowberg/i2cdevlib"
repo: "jrowberg/i2cdevlib"
license: "unknown"
stars: 4339
language: "C++"
created: "2011-07-26"
updated: "2025-08-04"
forks: 7382
open_issues: 270
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2154
archived: false
flags: ["unverified"]
risk_notes: "READMEにはライセンスの記載がなく、ライセンス条件は確認できない。投稿の自律移動・障害物回避機能をこのリポジトリ単体が提供するとは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136678119956201602"]
fetched_at: "2026-12-26T23:11:25.053027+00:00"
---

# I2C Device Library (i2cdevlib)

## 出来ること

- READMEによると、I2Cデバイス向けの、概ね統一されたクラス群を提供する。共通のI2CdevクラスがI2Cのビット・バイト単位の通信を抽象化し、個別のデバイスクラスには基本利用例を含むものがある。

## 目的・背景

- デバイスごとのクラスを整理し、I2C通信コードを個別クラスから分離して、Arduino、PIC、MSP430、Jennic、ソフトウェアによるビットバンギング等のプラットフォームへ移植しやすくすることを目的としている、とREADMEは説明する。

## 依存関係

- READMEはプラットフォーム別のコードを同一リポジトリに収録していると説明する。個別デバイスの使用条件や依存関係はデバイスごとに異なり、READMEだけでは特定の構成に必要な依存関係を確定できない。

## 実行条件

- READMEのArduino例では、関連するcoreとデバイスドライバをプロジェクトまたはライブラリ用フォルダへ移し、必要に応じてIDEのライブラリ再スキャンまたは再起動を行う。例として `/Arduino/I2Cdev` と `/Arduino/MPU6050` が挙げられている。特定のデバイス・プラットフォーム別の実行条件はREADMEだけでは網羅されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneするかZIPを取得する。2. 使用するプラットフォームのcoreと対象デバイスドライバをプロジェクトツリーまたはライブラリフォルダへコピーする。3. 必要に応じてIDEのライブラリ再スキャンまたは再起動を行う。使用例はデバイスごとのサンプルを参照する。

## 変更履歴

- 2026-12-26: 初回登録

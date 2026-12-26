---
name: "Desert Ant Core"
genre: "model-serving"
url: "https://github.com/Desert-Ant-Labs/desert-ant-core"
repo: "Desert-Ant-Labs/desert-ant-core"
license: "unknown"
stars: 491
language: "Swift"
created: "2026-07-09"
updated: "2026-12-23"
forks: 31
open_issues: 19
commits_30d: 89
commit_cadence: "daily"
commits_90d: 100
size_kb: 21800
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスを確認できず、測定値もlicense=unknown。利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136598701627908558"]
fetched_at: "2026-12-26T09:54:59.023700+00:00"
---

# Desert Ant Core

## 出来ること

- READMEでは、オンデバイスの音声認識、音声補正、個人情報の検出・マスキング、絵文字候補、画像理解などのSDKを案内している。Clearは音声のノイズ除去、残響除去、音量正規化を行うモデルとして説明されている。これらはREADMEの機能説明であり、独立した実測結果ではない。

## 目的・背景

- アプリにオンデバイスの音声認識、音声補正、個人情報のマスキングなどを追加するためのSDK群。READMEは、モデルが端末上で動作し、テキスト・音声・画像が端末外へ出ないと説明している。

## 依存関係

- Swift、Kotlin、JavaScript/TypeScript向けSDKを提供。Androidの例ではGradle依存関係としてBOMとモデル別ライブラリを指定している。

## 実行条件

- README記載の条件は、Apple向けSwiftがiOS 18以降、macOS 15以降、tvOS 18以降、visionOS 2以降、Swift 6.2以降（Xcode 26）。Windows向けSwiftはx64、Swift 6.2以降。Android SDKはAPI 24以降、Kotlin 2.3以降で、arm64-v8aとx86_64に対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AndroidではGradleのリポジトリにGoogleとMaven Centralを設定し、BOM（例：ai.desertant:bom:7.1.1）と必要なモデルの依存関係を追加する。SwiftではSwift Package Managerでリポジトリを追加し、利用するモデルの製品をアプリに追加する。

## 変更履歴

- 2026-12-26: 初回登録

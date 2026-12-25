---
name: "Fabric"
genre: "3d-motion"
url: "https://github.com/Fabric-Project/Fabric"
repo: "Fabric-Project/Fabric"
stars: 617
forks: 35
open_issues: 80
size_kb: 183616
language: "Swift"
created: "2025-04-28"
updated: "2026-12-14"
archived: false
license: "BSD-3-Clause"
commits_30d: 61
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2123385810959413378"]
fetched_at: "2026-12-25T01:53:22.196322+00:00"
---

# Fabric

## 出来ること

- READMEでは、ノードを組み合わせた3Dグラフィックス、画像処理、音声反応型シーン、画像・動画解析の制作を紹介している。PBR、シェーダーのライブ編集、GPU Compute、画像ベース照明、3Dモデル読み込み、ローカルLLM呼び出しなどを挙げている。制作したシーンはSDKを通じて他のアプリに組み込めるとしている。

## 目的・背景

- Anton Mariniによる、Quartz Composerの設計思想に着想を得たクリエイティブコーディング環境。Satinを基盤とし、LygiaのMetal移植版を画像エフェクトなどに利用する。カスタムノードを追加するためのプラグインSDKも提供する。

## 依存関係

- 開発者向けREADMEでは、Satin、Syphon、HapInAVFoundationをサブモジュール依存として明記している。Fabric EditorはSwiftとSwiftUI、SatinはSwiftとC++で記述されている。

## 実行条件

- READMEの要件はmacOS 15以上、Xcode 15以上。AppleのMetalを前提とし、クロスプラットフォーム対応の予定はないと説明している。開発途上である旨の警告があり、署名済みアプリはReleasesで案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発者向け手順では、サブモジュール込みで取得する。取得済みなら `git submodule update --init --recursive` を実行する。macOS向けビルドでは `./scripts/build-syphon-xcframework.sh` と `./scripts/build-hapinavfoundation-xcframework.sh` を実行し、`Config/Local.xcconfig.example` を `Config/Local.xcconfig` にコピーしてApple DeveloperのチームIDを設定する。XcodeでFabric Editorをアクティブターゲットにしてビルド・実行する。

## 変更履歴

- 2026-12-25: 初回登録

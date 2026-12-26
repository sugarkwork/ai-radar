---
name: "VRMKit"
genre: "3d-motion"
url: "https://github.com/tattn/VRMKit"
repo: "tattn/VRMKit"
license: "MIT"
stars: 208
language: "Swift"
created: "2018-09-12"
updated: "2026-12-24"
forks: 41
open_issues: 2
commits_30d: 31
commit_cadence: "daily"
commits_90d: 100
size_kb: 31802
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「アニメーション、スキニング、制約、spring boneが毎フレーム自動更新」という記述のうち、READMEではモデルの自動更新と各機能は確認できるが、「制約」の対応は確認できない。RealityKitの描画制約として、三角形以外のプリミティブは描画されず、頂点カラーは無視されるなどの制限がある。実機での動作は未検証。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2123989784742015271"]
fetched_at: "2026-12-26T08:17:44.898146+00:00"
---

# VRMKit

## 出来ること

- VRM 0.x/1.0の読み込みとRealityKitでの描画、表情（blend shape）、ボーンアニメーション、spring bone物理、視線制御、MToonおよびカスタムマテリアルシェーダーに対応。アニメーション付きのglTF/GLB描画、.vrmaアニメーションのリターゲット、glTF/VRMの編集とGLB保存もREADMEに記載されている。

## 目的・背景

- SwiftからVRMモデルを読み込み、RealityKitで描画・操作するためのライブラリ。READMEはVRMローダーとVRMレンダラーとして説明している。

## 依存関係

- READMEの要件はSwift 6.0以上。RealityKitレンダリングではAppleのRealityKitおよびSwiftUIを使う例が掲載されている。

## 実行条件

- README記載の対応OSはVRMKitがiOS 15.0以上、macOS 12.0以上、visionOS 2.0以上、watchOS 8.0以上。VRMRealityKitはiOS 18.0以上、macOS 15.0以上、visionOS 2.0以上。visionOSではRealityKitのCustomMaterialが利用できないため、MToonはUnlit/PBRにフォールバックすると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Swift Package Managerで`.package(url: "https://github.com/tattn/VRMKit.git", from: "0.11.0")`を追加し、`import VRMKit`後に`let vrm = try VRM(named: "model.vrm")`で読み込む。RealityKit描画は`import VRMRealityKit`と`VRMEntityLoader(named: "model.vrm").loadEntity()`を使う。READMEには表情設定、ボーン操作、.vrma再生、glTF/GLB読み込み、編集・保存のコード例もある。

## 変更履歴

- 2026-12-26: 初回登録

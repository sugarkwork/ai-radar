---
name: "SceneView"
genre: "3d-motion"
url: "https://github.com/sceneview/sceneview"
repo: "sceneview/sceneview"
license: "Apache-2.0"
stars: 1416
language: "Kotlin"
created: "2021-11-09"
updated: "2026-12-28"
forks: 256
open_issues: 52
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4260841
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/hsianghui/status/2137458196080189518"]
fetched_at: "2026-12-28T23:42:25.385278+00:00"
---

# SceneView

## 出来ること

- Jetpack ComposeでglTF/GLBモデルを3D表示し、AndroidではARCoreを使った実空間への配置にも対応する。READMEにはAndroid Views/XML、Compose MultiplatformのAndroid・desktop向けビューア、Web向けの入口も記載されている。

## 目的・背景

- ゲームエンジンを組み込まず、Jetpack ComposeおよびWebアプリに宣言的な3D表示を追加するSDKとして説明されている。AndroidのレンダリングにはFilamentを利用する。

## 依存関係

- README記載のAndroid依存はFilament 1.77.3、ARCore 1.57.0、Compose BOM 2026.09.00、Kotlin 2.4.21。Androidアプリの基本導入例は `implementation("io.github.sceneview:sceneview:4.85.0")`。

## 実行条件

- READMEでは、古いAndroidアプリに導入する場合の要件としてcompileSdk 37、Kotlin 2.3以上、AGP 9.0.1以上を案内。SceneView本体やデモをソースからビルドする場合はJDK 21以上が必要と記載されている。AR利用にはARCore対応端末が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Androidアプリに `io.github.sceneview:sceneview:4.85.0` を依存追加し、Composable内で `SceneView(stage = SceneStage.Studio)` を呼ぶ。`rememberModelInstance(modelLoader, "https://sceneview.dev/models/platforms/ToyCar.glb")` でモデルを読み込み、返ったインスタンスを `ModelNode` に渡す。アプリ内の素材を使う場合は `app/src/main/assets/models/toy_car.glb` に置き、パス `models/toy_car.glb` を指定する。

## 変更履歴

- 2026-12-28: 初回登録

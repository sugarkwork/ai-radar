---
name: "camera-controls"
genre: "3d-motion"
url: "https://github.com/yomotsu/camera-controls"
repo: "yomotsu/camera-controls"
license: "MIT"
stars: 2454
language: "TypeScript"
created: "2017-07-17"
updated: "2026-10-21"
forks: 301
open_issues: 104
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2950
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/0xnoonez/status/2119394796741546311"]
fetched_at: "2026-11-23T06:14:48.075261+00:00"
---

# camera-controls

> 出典の確認日時: 2026-11-23 06:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- three.jsのPerspectiveCameraまたはOrthographicCameraを操作します。軌道回転、ドリー、パンに加え、遷移、境界、入力設定、オートローテーション、ポインターロックなどの機能例がREADMEに掲載されています。

## 目的・背景

- three.jsのOrbitControlsに似たカメラ操作を提供し、滑らかな遷移と追加機能を備えるライブラリとして説明されています。

## 依存関係

- three.jsを事前にインストールし、CameraControlsのインスタンス生成前にCameraControls.install({ THREE })を呼び出す必要があります。READMEでは、バンドルサイズを抑えるため必要なthree.jsクラスだけを渡す方法も説明されています。

## 実行条件

- three.jsを使うJavaScript環境が必要です。README記載の基本例では、カメラとrenderer.domElementからインスタンスを作成し、アニメーションループでupdate(delta)を呼び出します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、three.jsとCameraControlsをimportし、CameraControls.install({ THREE })を実行します。PerspectiveCameraとrenderer.domElementを渡してCameraControlsを作成し、アニメーションループ内でcameraControls.update(clock.getDelta())を呼び出します。

## 変更履歴

- 2026-12-05: 初回登録

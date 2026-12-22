---
name: "X2-perception"
genre: "3d-motion"
url: "https://github.com/AgibotTech/X2-perception"
flags: ["unverified"]
risk_notes: "認識精度、人物検出、障害物検出の保証はない。出力を衝突判断の唯一の根拠にしてはならない。FFSのネイティブコードは非商用研究用途に制限され、UltralyticsはAGPL v3。現場評価・校正・受入試験が必要。 GitHub APIでライセンスを確認できていません。"
repo: "AgibotTech/X2-perception"
stars: 2
forks: 1
open_issues: 0
size_kb: 89740
language: "Python"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134126442246201434"]
fetched_at: "2026-12-22T14:37:55.680375+00:00"
---

# X2-perception

## 出来ること

- READMEによると、FFSまたはLiteAnyStereoV2 LAS2-Hでステレオ深度を生成し、局所標高地図と占有格子を出力する。YOLOによるセグメンテーション画像と人物マーカーも扱う。

## 目的・背景

- AgiBot X2のナビゲーション向け認識モジュール。TensorRT推論ラッパー、Jetson向けステレオ処理、ROS 2地図配信を組み合わせた参照実装。

## 依存関係

- CUDA 12.6、TensorRT 10.7、ROS 2 Humble、grid_map_msgs、Rootless Podman、camera HAL、DDS設定、aimdk_msgs。モデルとエンジンの条件は第三者通知と各マニフェストを参照。

## 実行条件

- AgiBot X2 PC2（Jetson Orin NX、aarch64）、AimDK 1.2、Ubuntu 22.04、Python 3.10、アカウントagi。空きメモリ最低3.5 GiB。ファームウェアとSDKの版を一致させる。統合時はロボットを静止させるか、現場担当者が安全を確認し、ハードウェア非常停止にアクセスできる状態にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://x2-aimdk.agibot.com/ からSDKと版情報を取得する。
2. サイトの「develop in a container」に従い localhost/agi/aimdk-dev:dev を構築する。
3. docs/en/getting-started.md に沿って環境、コンテナ、ビルドを準備する。
4. 起動前に競合するネイティブの perception のみを停止する。
5. docs/en/usage-examples.md で起動・出力確認・校正の手順を参照する。

## 変更履歴

- 2026-12-22: 初回登録

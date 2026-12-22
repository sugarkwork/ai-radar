---
name: "GaussianSplats3D"
genre: "3d-motion"
url: "https://github.com/mkkellogg/GaussianSplats3D"
flags: ["unverified"]
risk_notes: "作者は積極的な開発を終了したと明記。高速移動時の描画乱れ、モバイル性能の問題、巨大なシーンでのクラッシュを報告している。unverified（実用性・再現性は未確認）。"
repo: "mkkellogg/GaussianSplats3D"
stars: 3004
forks: 385
open_issues: 95
size_kb: 3725
language: "JavaScript"
created: "2023-09-26"
updated: "2025-10-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/shmidtqq/status/2121675115372925080"]
fetched_at: "2026-12-21T09:59:28.160205+00:00"
---

# GaussianSplats3D

## 出来ること

- READMEによると、.ply、.splat、独自の圧縮形式 .ksplat を表示できる。Three.jsのシーンとの併用、WebXR、1次・2次球面調和関数に対応する。.ply と .splat から .ksplat への変換も提供する。

## 目的・背景

- 2D画像から生成された3D Gaussian Splattingシーンをブラウザで閲覧するためのレンダラー。作者はCPUでのソート、移動時の描画乱れ、球面調和関数の次数に応じた描画数の上限を説明している。

## 依存関係

- Three.jsベースのESモジュール。npmでパッケージを導入できる。依存パッケージのバージョンは添付READMEでは確認できない。

## 実行条件

- ブラウザで利用するThree.jsベースのビューアー。ソースからのビルドはLinux・macOS向けとWindows向けでコマンドが異なる。デモのローカル表示には別途シーンデータが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. npm install @mkkellogg/gaussian-splats-3d を実行する。
2. GaussianSplats3D.Viewer を作成し、cameraUp、initialCameraPosition、initialCameraLookAt を設定する。
3. addSplatScene() に .ply、.splat、.ksplat のパスを渡す。
4. 読み込み完了後に viewer.start() を呼ぶ。

## 変更履歴

- 2026-12-22: 初回登録

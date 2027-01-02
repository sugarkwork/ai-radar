---
name: "Vulkan Gaussian Splatting"
genre: "other"
url: "https://github.com/nvpro-samples/vk_gaussian_splatting"
repo: "nvpro-samples/vk_gaussian_splatting"
license: "Apache-2.0"
stars: 543
language: "C++"
created: "2025-03-10"
updated: "2026-11-26"
forks: 60
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 71509
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130112626671919380"]
fetched_at: "2027-01-02T06:05:53.024246+00:00"
---

# Vulkan Gaussian Splatting

## 出来ること

- 3D Gaussian Splatting（3DGS）モデルをリアルタイム表示するビューア兼テストベッド。ラスタライズ、レイトレーシング、ハイブリッド方式の複数のレンダリングパイプラインを実装し、性能・画質・実装上のトレードオフを比較できる。モデルの再構成や学習は行わない。

## 目的・背景

- Vulkan APIを使った3DGSおよび関連方式のリアルタイム可視化について、各方式や最適化の性能・品質・実装上のトレードオフを調べるためのプロジェクト。日常的なスプラットモデルのビューアとしても利用できる。

## 依存関係

- READMEには具体的なビルド依存ライブラリの一覧は記載されていない。

## 実行条件

- NVIDIA GPUまたはVulkan 1.4を完全にサポートするGPU、64-bit WindowsまたはLinuxが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Releasesから利用OS向けのアーカイブを取得して展開し、vk_gaussian_splatting（Windowsではvk_gaussian_splatting.exe）を起動する。小型の3DGSサンプルを取得・展開し、flowers_1.plyをアプリのビューポートへドラッグ＆ドロップする。

## 変更履歴

- 2027-01-02: 初回登録

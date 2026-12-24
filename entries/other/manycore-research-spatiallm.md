---
name: "SpatialLM"
genre: "other"
url: "https://github.com/manycore-research/SpatialLM"
repo: "manycore-research/SpatialLM"
license: "unknown"
stars: 5214
language: "Python"
created: "2025-03-14"
updated: "2026-06-26"
forks: 448
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10367
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHubの取得済み情報でunknown。利用・再配布条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123332956492075230"]
fetched_at: "2026-12-24T22:32:35.288464+00:00"
---

# SpatialLM

## 出来ること

- 3D点群を入力し、壁・ドア・窓などの建築要素や、カテゴリ付きの向き付き3D物体ボックスを含む構造化シーン情報を生成する。READMEでは、SpatialLM1.1のタスクとして構造化再構成、レイアウト推定、3D物体検出を案内し、物体ボックス推定では59種類の家具カテゴリから検出対象を指定できるとしている。

## 目的・背景

- READMEによると、単眼動画、RGBD画像、LiDARセンサーなど異なるソースから得た点群を処理し、非構造の3D幾何データを構造化された3D表現に変換することを目的とする。用途としてロボティクス、自律ナビゲーション、屋内シーン解析を挙げている。

## 依存関係

- READMEのセットアップ例はPython 3.11、PyTorch 2.4.1、CUDA 12.4を使用し、Poetryで依存関係を導入する。SpatialLM1.0向けにtorchsparse、SpatialLM1.1向けにSonataを導入する手順が記載されている。

## 実行条件

- README記載のテスト環境はPython 3.11、PyTorch 2.4.1、CUDA 12.4。推論入力の点群は軸に整列しており、z軸が上方向であることが重要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリを取得してConda環境を作り、CUDA Toolkitとsparsehashを導入した後、Poetryで依存関係を導入する。続いて例のPLY点群を取得し、`python inference.py --point_cloud pcd/scene0000_00.ply --output scene0000_00.txt --model_path manycore-research/SpatialLM1.1-Qwen-0.5B`を実行する。家具カテゴリを限定する例では`--detect_type object --category bed nightstand`を指定する。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "Any6D"
genre: "3d-motion"
url: "https://github.com/taeyeopl/Any6D"
repo: "taeyeopl/Any6D"
license: "unknown"
stars: 524
language: "Jupyter Notebook"
created: "2025-03-21"
updated: "2025-08-31"
forks: 48
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 105792
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknownです。利用条件は確認できません。README記載の性能評価・頑健性は著者の説明で、独立した実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136333617689506070"]
fetched_at: "2026-12-25T17:17:29.871484+00:00"
---

# Any6D

## 出来ること

- 単一のRGB-Dアンカー画像を使い、未知物体について新しいシーンでの6D姿勢とサイズを推定するフレームワークです。著者は、遮蔽、重なりのない視点、照明や環境の大きな違いを含む条件で評価したと説明しています。

## 目的・背景

- テクスチャ付き3Dモデルや複数視点に頼る既存手法に対し、RGB-Dアンカーを使って2D-3D位置合わせと実寸スケール推定を行う研究として紹介されています。著者は5つのデータセットで評価したと記載しています。

## 依存関係

- READMEの導入例では、Python 3.9、CUDA 12.1、PyTorch 2.4.1、Eigen 3.4.0に加え、NVDiffRast、Kaolin 0.16.0、PyTorch3D 0.7.8+pt2.4.1cu121、SAM2、InstantMesh、bop_toolkitなどを導入します。

## 実行条件

- README記載の環境構築手順に従い、依存パッケージ、ビルド対象、各モデルのチェックポイントを用意します。デモは `python run_demo.py`、画像から3D生成を含める場合は `python run_demo.py --img_to_3d` と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に沿ってPython 3.9のconda環境を作り、依存関係を導入して各拡張をビルドし、FoundationPose・SAM2・InstantMeshのチェックポイントを配置します。その後 `python run_demo.py` を実行します。HO3Dではアンカー画像処理を `run_ho3d_anchor.py`、クエリ画像処理を `run_ho3d_query.py` で実行する例があります。

## 変更履歴

- 2026-12-25: 初回登録

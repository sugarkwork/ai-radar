---
name: "Neural Surface Priors for Editable Gaussian Splatting"
genre: "3d-motion"
url: "https://github.com/WJakubowska/NeuralSurfacePriors"
repo: "WJakubowska/NeuralSurfacePriors"
license: "MIT"
stars: 13
language: "Dockerfile"
created: "2024-11-25"
updated: "2024-12-06"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 67333
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された手順・機能の独立した実機検証は未実施。実用性と再現性は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2137277084519006688"]
fetched_at: "2026-12-28T05:33:16.368506+00:00"
---

# Neural Surface Priors for Editable Gaussian Splatting

## 出来ること

- 入力画像とカメラ姿勢からSDFを用いて形状を再構成し、メッシュを抽出してGaussian Splattingの表現を作成する。抽出メッシュを編集し、`transform.py`でその変更をGaussianのパラメータへ反映する手順がREADMEにある。メッシュ編集ソフトの例としてBlenderが記載されている。

## 目的・背景

- 画像データから形状と外観を編集しやすい表現として復元し、メッシュ調整をGaussian Splattingへ伝えることを目的とする。改善や視覚的忠実度に関する説明はREADMEの著者による主張であり、独立評価は確認していない。

## 依存関係

- READMEではDockerを事前に用意するよう案内し、初回コンテナ起動時に必要な依存関係をインストールすると説明している。

## 実行条件

- README記載の導入手順はリポジトリをcloneし、`build.sh`と`run.sh`を実行する。`run.sh`内のデータフォルダと出力先のパスを設定する。学習にはNeRF Syntheticデータセットを使う例が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、まずPermutoSDFを学習し、`create_my_meshes.py`でメッシュを生成する。続いて`3DGS_for_SDF`で学習し、生成メッシュをBlender等で編集して保存後、`transform.py`に元メッシュ名、編集後メッシュ名、Gaussian点群のパスを指定して変換する。

## 変更履歴

- 2026-12-28: 初回登録

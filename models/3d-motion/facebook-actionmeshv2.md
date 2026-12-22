---
name: "ActionMeshV2"
genre: "3d-motion"
url: "https://huggingface.co/facebook/ActionMeshV2"
model: "facebook/ActionMeshV2"
license: "other"
downloads: 51
likes: 82
created: "2026-12-10"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "モデルカードの表示ではInference Providersに未デプロイ。投稿者が案内するWebサンプルの実行可否・再現性は今回確認していない。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2135024902835232868"]
fetched_at: "2026-12-21T21:49:03+00:00"
---

# ActionMeshV2

## 出来ること

- 動画に合わせて3Dメッシュまたは3D Gaussianをアニメーション化するモデル。動画から3Dアセットを生成して動かす方法と、既存アセットを動画に合わせて動かす方法が公式資料に記載されている。機能の説明は公式資料に基づき、出力品質は独立検証していない。

## 目的・背景

- 公式モデルカードによると、3Dアセットを固定identityと128個の変形ノードに分解し、動画に条件付けたモデルでノードの動きを生成する設計。長い動画への対応は作者側の説明で、独立実測ではない。

## 収録ファイル

- Hugging Faceモデルページで重みとLICENSE.txtを確認。推論コード、サンプル、詳細な手順は別配布物である作者所属の公式GitHubリポジトリに掲載されている。

## 実行条件

- 公式READMEではNVIDIA GPU、PyTorch 2.4以上とCUDAに対応するtorchvisionが必要。README記載の依存導入にはdisoとgsplatも含まれる。入力は16フレーム以上の動画またはファイル名順のフレームフォルダ。既存アセットを使う場合はGLB/OBJメッシュまたはPLY形式の3D Gaussianを動画の先頭フレームに合わせ、Y-upで配置する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順例：`git clone https://github.com/facebookresearch/ActionMeshV2.git`、`cd ActionMeshV2`、`git submodule update --init --recursive`、`pip install -r requirements.txt`、`pip install -e .`、`pip install diso --no-build-isolation`、`pip install gsplat --no-binary gsplat --no-build-isolation`。動画からメッシュを生成する例は `python inference/video_to_4d.py --input video.mp4 --output output/`。既存メッシュを動画に合わせる例は `python inference/video_to_4d.py --input video.mp4 --asset mesh.glb --output output/`。GPUメモリが少ない場合は `--low_vram` を加える方法が記載されており、READMEは同じ結果で遅くなると説明。重みは初回実行時に自動取得されると公式資料に記載。

## 変更履歴

- 2026-12-22: 初回登録

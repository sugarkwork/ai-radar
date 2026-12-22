---
name: "CraftsMan3D"
genre: "3d-motion"
url: "https://github.com/HKUST-SAIL/CraftsMan3D"
repo: "HKUST-SAIL/CraftsMan3D"
license: "unknown"
stars: 836
language: "Python"
created: "2024-05-23"
updated: "2025-06-26"
forks: 56
open_issues: 39
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 21929
archived: false
flags: ["unverified"]
risk_notes: "READMEの環境構築例は別URLのリポジトリを指定しているため、対象リポジトリへの適用可否は不明。READMEではDoraVAE版を正式版と区別し、4視点条件付きモデルは未公開としている。ライセンスは取得情報から確定できない。実用・再現性未確認（unverified）。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134770822082617706"]
fetched_at: "2026-12-21T07:34:19.018480+00:00"
---

# CraftsMan3D

## 出来ること

- READMEによると、テキストや参照画像から3Dメッシュを生成し、粗い形状の生成後に表面を精細化できる。自動精細化とユーザー編集を用いた対話的な精細化を説明している。掲載コードでは画像からメッシュを生成し、OBJ形式で保存する。

## 目的・背景

- 造形の全体形状を先に作り、その後で表面の細部を整える制作工程を参考にした手法。多視点画像で条件付けした3D拡散モデルと、法線マップを利用する形状精細化を組み合わせる。READMEにある推論例は画像入力を使用する。

## 依存関係

- READMEの環境構築例はPython 3.10、PyTorch 2.5.1、torchvision 0.20.1、CUDA Toolkit 12.4、Ubuntu 22.04を記載。docker/requirements.txtとtorch-clusterも使用する。Docker用READMEへの案内がある。

## 実行条件

- 推論例はcuda:0とtorch.bfloat16を指定し、Hugging Faceのモデルまたはローカルの重みを読み込む。READMEに記載された学習・精細化のGPU構成は著者の実施環境であり、推論の最低要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推論例ではCraftsManPipeline.from_pretrained("craftsman3d/craftsman-DoraVAE", device="cuda:0", torch_dtype=torch.bfloat16)でモデルを読み込む。pipelineに画像URLを渡し、返されたmeshes[0]をmesh.export("werewolf.obj")で保存する。Gradioの例はpython gradio_app.py --model_path ./ckpts/craftsman。

## 変更履歴

- 2026-12-22: 初回登録

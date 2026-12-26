---
name: "NI-Tex: Non-isometric Image-based Garment Texture Generation"
genre: "3d-motion"
url: "https://github.com/SII-Hui/NI-Tex"
repo: "SII-Hui/NI-Tex"
license: "unknown"
stars: 94
language: "Python"
created: "2025-11-23"
updated: "2026-04-12"
forks: 10
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 121218
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行環境はCUDA 12.4搭載のH100/H200。GPUや他環境での実用性・再現性は未確認。リポジトリのライセンスはGitHub APIで不明で、READMEにも明記なし。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/thegreatest_sv/status/2123839541379518841"]
fetched_at: "2026-12-26T05:15:55.277590+00:00"
---

# NI-Tex: Non-isometric Image-based Garment Texture Generation

## 出来ること

- READMEでは、衣服メッシュと画像プロンプトを入力し、衣服向けテクスチャを生成するNI-Texの推論手順を案内している。著者は、非等長変形に対応した衣服テクスチャ生成と、シームレスなPBRテクスチャを目指す手法だと説明している。生成品質や実用性は独立検証されていない。

## 目的・背景

- READMEによると、物理シミュレーション由来の3D Garment Videosを使い、多様な変形に対して形状・素材の教師情報を揃える手法を提案している。Nano Bananaによる画像編集と、不確実性に基づく視点選択を用いた反復ベイキングを説明している。これらは著者による手法・効果の説明であり、独立実測ではない。

## 依存関係

- READMEの準備手順では、conda環境をenvironment.ymlから作成し、BasicSR 1.4.2、GFPGAN 1.3.8、RealESRGAN 0.3.0、PyTorch Geometric関連パッケージ、custom_rasterizerをインストールする。RealESRGAN重みとNI-Texの事前学習済み重みも別途配置する。

## 実行条件

- READMEにはCUDA 12.4、H100/H200環境と記載。入力はasset/cases配下のケースフォルダにmesh.glbとimage_prompt.pngの名前で配置し、inference.pyを実行する手順がある。READMEでは通常ケース向けにstep_100K.ckpt、難しい入力向けにstep_200K.ckptを推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) リポジトリをrecursive cloneし、environment.ymlからconda環境を作成して有効化。2) 指定されたパッケージとcustom_rasterizerをインストール。3) RealESRGAN_x4plus.pthをckptへ、NI-Texの事前学習済み重みをMODEL_CHECKPOINTSへ配置。4) asset/cases/任意のフォルダにmesh.glbとimage_prompt.pngを置く。5) `python inference.py --name "GeneratedMesh_shirt" --base cfgs/inference.yml --orth_scale 1.35 --output_dir InferenceResults/` を実行する。

## 変更履歴

- 2026-12-26: 初回登録

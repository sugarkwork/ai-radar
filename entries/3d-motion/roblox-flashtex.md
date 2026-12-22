---
name: "FlashTex"
genre: "3d-motion"
url: "https://github.com/Roblox/FlashTex"
repo: "Roblox/FlashTex"
license: "unknown"
stars: 171
language: "Python"
created: "2024-08-08"
updated: "2024-12-12"
forks: 10
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 267656
archived: true
flags: ["unverified"]
risk_notes: "実機での動作・再現性は未確認。GitHub API上のライセンス情報はunknownだが、READMEにはApache 2.0のバッジがあるため、適用条件はライセンス原文で確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134295188415603031"]
fetched_at: "2026-12-21T18:53:55.723146+00:00"
---

# FlashTex

## 出来ること

- テキストプロンプトと入力メッシュからテクスチャを生成する研究実装。READMEではLightControlNetを使うPBR手順で、テクスチャ画像に加えてroughness、metallic、normalの各マップを出力すると説明している。

## 目的・背景

- READMEの説明では、手作業による3Dメッシュのテクスチャ作成を効率化し、表面材質と照明を分離して異なる照明環境で再レンダリングできるテクスチャを目指す。これは著者らによる手法の説明であり、独立した性能検証ではない。

## 依存関係

- README記載の検証環境はLinux、PyTorch 2.0、CUDA 11.8。PyTorchとCUDAを導入し、PyTorch3Dをインストールした後、`pip install -r requirements.txt`を実行する。LightControlNetの事前学習済み重みはHugging Faceの`kangled/lightcontrolnet`を指定するとスクリプトが取得すると記載されている。

## 実行条件

- READMEはLinux、PyTorch 2.0、CUDA 11.8でのテストを記載。入力メッシュは`.obj`と`.glb`に対応すると説明している。READMEのライセンスバッジはApache 2.0だが、リポジトリAPIのライセンス値はunknown。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存関係を導入し、READMEの例に沿って`python generate_texture.py --input_mesh ./load/examples/horse_saddle_compressed.obj --output ./output/horse_saddle_pbr/ --prompt "horse saddle, leather, craft, sewing, tanning, 20-th century, best quality, hd" --rotation_y 180 --guidance_sds SDS_LightControlNet --pbr_material --controlnet_name kangled/lightcontrolnet`を実行する。READMEでは出力先にテクスチャ付きメッシュと各種マップ、可視化GIFが保存されるとしている。

## 変更履歴

- 2026-12-22: 初回登録

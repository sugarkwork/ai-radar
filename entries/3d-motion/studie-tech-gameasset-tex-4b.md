---
name: "GameAsset-Tex-4B"
genre: "3d-motion"
url: "https://github.com/studie-tech/GameAsset-Tex-4B"
repo: "studie-tech/GameAsset-Tex-4B"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 2222
archived: false
flags: ["unverified"]
risk_notes: "VRAM、速度、品質の数値はリポジトリ作者がREADMEで報告した値で、独立検証は未確認。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135767401148915791"]
fetched_at: "2026-12-23T19:10:27.169161+00:00"
---

# GameAsset-Tex-4B

## 出来ること

- 既存の3Dメッシュから複数視点のテクスチャ画像を生成し、UVアトラスへ焼き込むComfyUI用のカスタムノードとワークフローを提供する。READMEの例では1536pxの10視点から2048×2048のUVテクスチャを生成する。

## 目的・背景

- READMEでは、FLUX.2-klein-base-4Bを基盤にした3Dメッシュテクスチャ用の重みを提供し、ComfyUIで利用できるとしている。作者は、商用利用に制限のある9B系チェックポイントの代替を意図したと説明している。

## 依存関係

- ComfyUIとUltraTex-ComfyUI-nodesが必要。READMEは、FLUX.2-klein-base-4Bの拡散モデル、flux2-vae、GameAsset-Tex-4BのLoRA、foreground VAE decoder、empty Qwen3-4B conditioningファイルを指定している。Qwen3-4BをCLIPLoaderで読み込む場合は、付属の互換パッチノードを使う手順も記載されている。

## 実行条件

- READMEはNVIDIA GPUを案内し、12GB VRAM環境ではfp8_e4m3fnとempty_pos_4b.pt、tiled_decode=trueを推奨している。BF16のdefault設定は16GB以上を推奨。これらのVRAM値や速度はREADME記載の作者報告であり、独立検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GameAsset-Tex-4BをComfyUI/custom_nodes/へクローンし、UltraTex-ComfyUI-nodesと並べて配置してComfyUIを再起動する。2. README指定のFLUX.2-klein-base-4B、flux2-vae、LoRA、decoder、conditioningファイルを各ComfyUI/models/配下へ配置する。3. comfyui/gameasset_tex_4b_workflow.jsonをComfyUIで開き、UTXLoadMeshV2で.glb/.obj/.fbxメッシュを指定し、LoadImageで透過PNGを読み込んで実行する。

## 変更履歴

- 2026-12-23: 初回登録

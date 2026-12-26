---
name: "Voyager TRELLIS.2 Turbo for ComfyUI"
genre: "3d-motion"
url: "https://github.com/voyager-so/comfyui-voyager-trellis"
repo: "voyager-so/comfyui-voyager-trellis"
flags: ["unverified"]
risk_notes: "「最大4.5倍高速」はREADME記載の作者測定（700,000 triangles、2048² textures、各ワークフロー9回のwarm runsの中央値）に基づく主張で、独立検証は未確認。DINOv3の利用条件は別ライセンスとされるが、具体的な条件はこのREADMEでは不明。"
stars: 13
forks: 0
open_issues: 0
size_kb: 84
language: "Python"
created: "2026-12-16"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2136837602460434539"]
fetched_at: "2026-12-26T16:33:58.330017+00:00"
---

# Voyager TRELLIS.2 Turbo for ComfyUI

## 出来ること

- ComfyUI標準のTRELLIS.2コードを使う画像から3D生成用ノード群。10個の形状プレビューを一括生成し、選んだ形状をテクスチャ付きGLBに精細化するワークフローと、標準の7ノード出力処理を置き換える高速GLB出力ノードを提供するとREADMEに記載。

## 目的・背景

- READMEによると、複数の形状候補から選んでGLB化する流れを提供し、標準ノードのバッチ処理で空または退化した構造があると全体が失敗する問題への対処も含む。高速出力は依存関係がない場合にComfyUI標準の出力チェーンへフォールバックすると説明されている。

## 依存関係

- ComfyUI標準ローダー（Diffusion Model、VAE 2個、CLIP Vision）とTRELLIS.2コードを使用。高速出力にはwarp-lang、meshoptimizer、xatlas、opencvが必要とREADMEに記載。

## 実行条件

- ComfyUI 0.45.5以降が必要。READMEではv0.45.5（03d670be）でテストしたと記載。対応する拡散モデルとしてTRELLIS.2-Turboの`trellis_2_turbo_bf16.safetensors`またはComfy-Orgの`trellis_2_bf16.safetensors`を挙げ、shape VAE、texture VAE、DINOv3 CLIP Visionのモデルファイルも指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのManagerから`comfy node install comfyui-voyager-trellis`で導入するか、リポジトリを`ComfyUI/custom_nodes/`へ配置して`pip install -r requirements.txt`を実行する。`workflows/`内のAPI形式JSONをキャンバスへドラッグして利用できる。READMEにはstock nodes、fast export、10候補生成からRefineする3種類のワークフローが記載されている。

## 変更履歴

- 2026-12-26: 初回登録

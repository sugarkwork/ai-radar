---
name: "TRELLIS.2 Turbo by Voyager"
genre: "3d-motion"
url: "https://huggingface.co/voyager-so/TRELLIS.2-Turbo"
model: "voyager-so/TRELLIS.2-Turbo"
license: "mit"
downloads: 7033
likes: 20
created: "2026-11-17"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "最大4.5倍の速度向上や品質評価は配布者Voyagerの記載による自己評価で、独立検証ではない。記載された速度比較はComfyUI 0.45.5、H100またはL40S、9回のwarm runで、Turbo重みだけでなくVoyagerノードパックとVoyagerFastExportを含む構成。単体の重み差し替えではstock workflowの1アセット当たり速度向上はないとモデルカードに記載。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ren_ai_coach/status/2136791017894314314"]
fetched_at: "2026-12-26T14:44:40.451200+00:00"
---

# TRELLIS.2 Turbo by Voyager

## 出来ること

- 画像を入力し、形状とPBRテクスチャを持つ3Dアセットを生成してGLBとして書き出す画像から3Dへのモデル。配布者はTRELLIS.2 TurboをTRELLIS.2の高速化派生と説明している。ComfyUI向けの重みとワークフロー、任意のVoyagerノードパックが配布されている。

## 目的・背景

- Microsoft TRELLIS.2の構成のうち、512形状フローを4ステップに蒸留し、1024形状フローにSMD-TRELLIS.2の4ステップ形状LoRAを統合した配布物。疎構造フローとテクスチャフロー、VAE、デコーダー、画像エンコーダーは元モデルのままとモデルカードに記載。速度・品質の比較値は配布者の評価であり、独立実測として扱わない。

## 収録ファイル

- モデルカード記載の主なファイルは、ComfyUI用bf16重み `comfyui/trellis_2_turbo_bf16.safetensors`（10.3 GB）、int8重み `comfyui/trellis_2_turbo_int8_convrot.safetensors`（5.3 GB）、元のTRELLIS.2レイアウトの `pipeline.json` と `ckpts/`、および `workflows/*.json`。ComfyUI用のVAE 2点とDINOv3画像エンコーダーは別途必要で、このリポジトリには含まれない。

## 実行条件

- 配布者記載のstock ComfyUI手順はComfyUI 0.45.5以降が必要。bf16重み、Comfy-Org/TRELLIS.2由来のVAE 2点、`dino_v3_vit_l.safetensors` をそれぞれ所定のモデルディレクトリへ置く。モデルカードはDINOv3の利用にMetaの別ライセンス確認が必要と記載。Voyagerノードを使う場合はノードリポジトリとrequirementsの導入が必要。Microsoft元リポジトリの実装条件はLinuxでテスト、NVIDIA GPU 24GB以上、CUDA Toolkit推奨12.4、Python 3.8以上、Conda推奨。ただしこれは元実装のREADME記載であり、stock ComfyUI経路の条件と混同しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- stock ComfyUIではbf16重みを `ComfyUI/models/diffusion_models/`、VAE 2点を `models/vae/`、DINOv3重みを `models/clip_vision/` に配置し、付属の `workflows/trellis2_turbo_stock_nodes_api.json` またはComfyUIのTRELLIS.2テンプレートでモデルを選ぶ。512と1024のshape KSamplerをsteps 4、CFG 1.0に設定する。疎構造KSampler（12 steps、CFG 7.5）とtexture KSampler（12 steps、CFG 1）はテンプレート設定のままにする。VoyagerノードパックのVariations、Refine → GLB、Fast GLB Exportを使う別手順もモデルカードにある。

## 変更履歴

- 2026-12-26: 初回登録

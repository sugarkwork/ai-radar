---
name: "Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism"
genre: "video-gen"
url: "https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism"
model: "OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism"
license: "other"
flags: ["unverified"]
risk_notes: "ライセンス欄はMiniMax H3 Community Licenseと上流モデル／LoRAのライセンスを継承すると記載されている。各上流素材を含む利用条件の詳細は、それぞれのライセンス確認が必要。"
downloads: 0
likes: 53
created: "2026-11-24"
updated: "2026-11-24"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2125415221389066367"]
fetched_at: "2026-12-28T09:51:14+00:00"
---

# Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism

## 出来ること

- 配布元の説明によると、Sulphur-3、10Eros-Max 8stepTurbo、Singularity V2 (ref2va) の3-way Tri-PRISMマージを基にしたMiniMax H3系の動画生成用拡散モデル。BF16版と、INT8 ConvRot量子化版が公開されている。

## 目的・背景

- 作者は単純な3モデル平均ではなく、Spectral Denoise、3-Way Hyperspherical Fréchet SLERP、Sign-Conflict Mediation、Row Magnitude Re-Anchorを使うTri-PRISMマージと説明している。rank-8 AdaLN curve foldingとLoRAの逐次適用もモデルカードに記載。これらの効果や品質は作者の説明であり、独立した評価結果ではない。

## 収録ファイル

- BF16拡散モデル、INT8 ConvRot版、merge_report.json、SkinSample.mp4。モデルカードの現在のファイル一覧では、重みファイル名はREADME本文の記載から変更されている。

## 実行条件

- ComfyUIで利用。INT8 ConvRot版はComfyUI v0.27.0以上が必要とモデルカードに記載。必要なGPU、VRAM、その他の実行環境条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- いずれかの.safetensorsファイルをComfyUI/models/diffusion_models/に置き、Load Diffusion Model（UNETLoader）で読み込む。INT8 ConvRot版はComfyUI v0.27.0以上を使用する。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "MiniMax H3 Tri-PRISM TurboFusion"
genre: "video-gen"
url: "https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion"
model: "OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion"
license: "other"
flags: ["unverified"]
risk_notes: "マージ・量子化の数値や画質に関する記述はモデル作者の報告で、独立した実測ではありません。ファイルごとに必要なComfyUI版や対応ハードウェアが異なります。利用条件はMiniMax H3 Community Licenseと上流モデル等のライセンスを継承するとされています。"
downloads: 0
likes: 272
created: "2026-11-24"
updated: "2026-12-14"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/SlipperyGem/status/2126173342231331211"]
fetched_at: "2026-12-15T08:33:58Z"
---

# MiniMax H3 Tri-PRISM TurboFusion

## 出来ること

- 作者のモデルカードでは、Sulphur-3、10Eros-Max 8stepTurbo、Singularity V2 (ref2va) の3-way mergeを基に、LightX2V Turbo-Fusion 8-stepとMMH3 Realism Sliderを組み込んだComfyUI用のMiniMax H3モデルと説明されています。画像からの動画生成およびテキストからの動画生成のタグが付いています。効果や出力品質は作者の説明であり、独立評価は確認していません。

## 目的・背景

- 投稿者は3つのモデルを個別に選ぶのに困るため、それらを統合したマージが理にかなうと述べています。これは投稿者の動機です。

## 収録ファイル

- モデルカードにはBF16、INT8 ConvRot、W6A8、W4A8 Mixed、H3-Tiny派生など複数の.safetensorsファイルと、merge_report.json / quant_report.jsonが列挙されています。カードの更新欄にはSenseNova-Realita V1.0とのハイブリッドファイルもあります。

## 実行条件

- カード記載のW6A8版はComfyUI >= v0.45.0のnative w6a8_int8対応が必要で、Ampere SM 80+を推奨。W4A8 Mixed版はComfyUI >= v0.31.0でnative読み込み、またはComfyUI-W4A8-Loader経由とされています。SenseNova-Realita派生のINT8 ConvRot版はComfyUI >= v0.27.0が必要と記載されています。必要なGPUメモリ等の一般的な実行条件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カードの標準TurboFusionファイルについての手順: .safetensorsファイルをComfyUI/models/diffusion_models/に置き、Load Diffusion Model (UNETLoader)で選択します。推奨設定は8 steps、Euler、video flow shift 12、audio flow shift 3です。SenseNova-Realita派生ファイルは別設定と記載されているため、標準版の設定を流用しないでください。

## 変更履歴

- 2026-12-15: 初回登録

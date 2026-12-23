---
name: "Minimax-h3_Singularity-x-10Eros-Max_PRISM"
genre: "video-gen"
url: "https://huggingface.co/OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM"
model: "OliviaRossi/Minimax-h3_Singularity-x-10Eros-Max_PRISM"
license: "other"
flags: ["unverified"]
risk_notes: "ライセンスはotherで、元モデルの条件に従うとの記載。具体的な利用許諾条件は元モデルで確認が必要。投稿の速度・画質・VRAM測定値は投稿者の報告で、独立確認できていない。16GB/24GB GPUでの動作保証や必要な全依存関係はモデルカードに明記されていない。"
downloads: 374261
likes: 435
created: "2026-10-24"
updated: "2026-11-03"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/superfang119/status/2135337060454010956"]
fetched_at: "2026-12-23T22:20:48Z"
---

# Minimax-h3_Singularity-x-10Eros-Max_PRISM

## 出来ること

- MiniMax H3 Ref2VAのファインチューニング済み重みをマージしたモデル。配布者はPRISM_DMAD_PDMD_int8を8ステップ・Turbo LoRA不要の設定で紹介している。低VRAM向けとしてw6a8_g32版も配布している。

## 目的・背景

- 配布者によると、WarmBloodAban/Minimax-h3_SingularityとTenStrip/10Eros-Maxを独自のPRISM手法で統合したもの。READMEは差分のSVD分解、SLERPによる方向補間、符号競合の調整、行ノルムの再調整を説明する。元投稿の高速化や肌の質感に関する比較は投稿者自身の測定報告。

## 収録ファイル

- PRISM_DMAD_PDMD_int8.safetensors、PRISM_DMAD_PDMD_w6a8_g32.safetensors、PRISMのfp16/int8/w6a8版、PikaFlexやTURBO系の派生重み、サンプル動画、merge_recipe.json、merge_report.jsonが一覧にある。掲載サイズはDMAD/PDMDのint8が20.3 GB、w6a8_g32が15.9 GB。投稿記載の18.89 GB/14.81 GBは二進単位のGiB換算にほぼ相当する。

## 実行条件

- 配布者は低VRAM向けにw6a8_g32を案内している。モデルカードにGPUの最低要件、OS、依存パッケージの完全な一覧はない。投稿者はComfyUIの段階的オフロードを併用した選択を紹介している。利用前に元モデルのライセンス条件を確認する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのFilesから対象のsafetensorsを選ぶ。配布者が示すPRISM_DMAD_PDMD_int8の設定は8 steps、Euler/Beta57、Shift 12/3、Turbo LoRAなし。低VRAM向けの選択肢はPRISM_DMAD_PDMD_w6a8_g32。投稿者はsimpleとの比較も報告している。

## 変更履歴

- 2026-12-23: 初回登録

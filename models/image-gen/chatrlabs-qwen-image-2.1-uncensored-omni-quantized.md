---
name: "ChatR Labs Uncensored Omni — Quantized"
genre: "image-gen"
url: "https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized"
model: "chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized"
license: "other"
flags: ["unverified"]
risk_notes: "4.47 GBはQ4_K_M変換器ファイルのサイズであり、モデル一式の容量ではない。テキストエンコーダー、プロセッサー、VAEは含まれず、ベースリポジトリから別途用意する必要がある。利用料金、アクセス条件、動作条件は構成に依存するため、投稿の「制限なし」「費用不要」は一般条件として確認できない。配布元記載の利用許諾はQwen Research License Agreementで、別途許諾がない限り非商用の研究・評価用途に限定。"
downloads: 1423375
likes: 1729
created: "2026-11-03"
updated: "2026-12-04"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/SolhawkGo/status/2132149225861554498"]
fetched_at: "2026-12-15T06:39:18Z"
---

# ChatR Labs Uncensored Omni — Quantized

## 出来ること

- 配布元は、Qwen-Image-2.1をベースにしたコミュニティ改変版として、テキストからの画像生成と画像編集に対応すると説明。GGUF、FP8、INT8、NF4などの量子化ビルドを掲載し、ComfyUIとDiffusersでの利用例を示している。

## 目的・背景

- ChatR Labsのrank-128 Omni adapterをベースモデルに強度1.0でマージし、量子化したコミュニティ版。配布元は「uncensored」をリリース名・意図の説明に用いる一方、特定の概念が必ず生成される保証とはしていない。

## 収録ファイル

- 量子化された変換器の重みを収録。例としてGGUF Q4_K_Mは4.47 GB、Q4_0は4.20 GB。テキストエンコーダー、プロセッサー、VAEは含まれず、ベースモデルから別途用意する必要がある。

## 実行条件

- 配布元のComfyUIワークフロー例はComfyUI 0.39.0とfrontend 1.53.6で確認したと記載。GGUF利用では対応するGGUFローダーが必要で、対応するレイアウトもローダーに依存する。配布元のRTX 5090測定ではQ5_K_MのピークVRAMは約8 GBと報告されているが、編集などでは追加メモリーが必要とされる。これらは配布元の記載で、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIでは変換器をmodels/diffusion_models、テキストエンコーダーをmodels/text_encoders、VAEをmodels/vaeに置き、GGUFの場合は「Unet Loader (GGUF)」で読み込む。配布元の推奨設定例は35 steps、CFG 5.0、sampler er_sde、scheduler simple。DiffusersではQwenImage21Transformer2DModel.from_single_fileでGGUF変換器を読み込み、ベースモデルのQwenImage21Pipelineに渡してenable_model_cpu_offload()を設定する例がある。

## 変更履歴

- 2026-12-15: 初回登録

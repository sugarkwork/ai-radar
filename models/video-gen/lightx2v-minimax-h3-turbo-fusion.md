---
name: "MiniMax-H3 Turbo Fusion"
genre: "video-gen"
url: "https://huggingface.co/lightx2v/Minimax-H3-Turbo-Fusion"
model: "lightx2v/Minimax-H3-Turbo-Fusion"
license: "other"
downloads: 176602
likes: 184
created: "2026-11-24"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "配布元はMiniMax H3 Community License Agreementを表示し、再配布・利用前にLICENSE、NOTICE、上流モデルの条件を確認するよう案内している。具体的な許諾条件はこの確認では精査していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/sep_is_heim/status/2137041171864244619"]
fetched_at: "2026-12-27T06:34:08Z"
---

# MiniMax-H3 Turbo Fusion

## 出来ること

- MiniMax-H3向けの融合LoRA。配布元の説明では、LightX2VのRef2VA蒸留チェックポイント、PikaのRef2VA Flex adapter、LarryのTurbo v4 step-600 EMAを1つにまとめ、推論時に3つのadapterを重ねる必要をなくす。4-step版と8-step版があり、各々FullとLite r32、LightX2V/Diffusers形式とComfyUI形式を用意。

## 目的・背景

- 配布者はPikaのFlex Turbo LoRA公開に触発された独自のLightX2V融合版と説明し、Pika公式リリースではないと明記している。

## 収録ファイル

- 4-step/8-stepそれぞれにFullとLite r32の配布ファイルがあり、LightX2V/Diffusers形式とComfyUI形式を選べる。Lite r32は配布者の説明によると、層ごとのQR-product truncated-SVD近似。スペクトルエネルギー保持率の記載は重み空間の統計であり、知覚品質の評価値ではない。

## 実行条件

- 配布者の推奨設定はEuler sampler、video flow shift 12、audio flow shift 3。ComfyUI形式はQ/K/Vを融合した変換版。実行環境のハードウェア要件や必要バージョンはモデルカードに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 利用するローダーに合わせて4-stepまたは8-stepのFull/Lite r32を1つ選ぶ。コンポーネントLoRAの更新は融合済みのため、元の各LoRAをさらに重ねない。ComfyUIでは_comfyui付きのファイル、その他はLightX2V/Diffusers形式を使う。推奨設定はEuler sampler、video flow shift 12、audio flow shift 3。これらは配布者の記載で、こちらで実行検証した結果ではない。

## 変更履歴

- 2026-12-27: 初回登録

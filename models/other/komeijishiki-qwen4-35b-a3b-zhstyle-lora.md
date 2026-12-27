---
name: "Qwen4-35B-A3B-ZhStyle-LoRA"
genre: "other"
url: "https://huggingface.co/komeijishiki/Qwen4-35B-A3B-ZhStyle-LoRA"
model: "komeijishiki/Qwen4-35B-A3B-ZhStyle-LoRA"
license: "apache-2.0"
downloads: 289
likes: 12
created: "2026-12-08"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "投稿はLoRA 2種を統合した別モデルを告知している。この掲載対象はkomeijishiki/Qwen4-35B-A3B-ZhStyle-LoRA。カード記載の評価結果・効果は配布者の報告で、独立検証ではない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/support_huihui/status/2131781420217778478"]
fetched_at: "2026-12-27T08:41:23Z"
---

# Qwen4-35B-A3B-ZhStyle-LoRA

## 出来ること

- Qwen/Qwen4-35B-A3B-FP8向けのLoRAアダプター。モデルカードは、中国語の文章スタイルを整える目的として、自然な現代書き言葉、段落形式の切り替え、英語語句の混入や定型的な締めくくりの抑制などを説明している。コード、ツール呼び出し、一般推論のデータも学習に含めたとの記載がある。

## 目的・背景

- 配布者は、中国語出力の文体・段落形式や、役割指示への追従を調整する目的で学習したと説明している。モデルカードの評価欄では、44問のブラインド評価などの結果を配布者自身の報告として掲載している。独立した再評価は確認していない。

## 収録ファイル

- カード記載では、リポジトリ直下に推奨アダプターのadapter_model.safetensors、adapter_config.json、router_lora_meta.jsonを収録。tools/qwen4_router_lora.pyに統合ローダー等、tools/build_exl3_lora_overlay_v2.pyにEXL3用オーバーレイ作成スクリプトがある。

## 実行条件

- カード記載のTransformers + PEFT手順では、Qwen/Qwen4-35B-A3B-FP8をtrust_remote_code=True、bfloat16、device_map="auto"で読み込む。MoEルーター分のアダプター行列も読み込むため、付属ローダーを使う。vLLMのルーターLoRA対応はビルドに依存すると記載。必要なGPUメモリなどの推論時要件は明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、AutoModelForImageTextToTextとAutoTokenizerでベースモデルを読み込み、snapshot_downloadでこのリポジトリを取得した後、tools/qwen4_router_lora.pyのload_unified_peft_adapterでアダプターを適用する。配布者は公式のthinking-mode設定としてtemperature 1.0、top_p 0.95、top_k 20、min_p 0を提示し、低温では推論の反復が起きやすいと説明している。

## 変更履歴

- 2026-12-27: 初回登録

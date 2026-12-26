---
name: "Qwen4-35B-A3B-ja-clean-Uncensored-Heretic"
genre: "model-serving"
url: "https://huggingface.co/OS-Software/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic"
model: "OS-Software/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能表は配布者がUD-Q4_K_XL GGUFで評価した結果。独立再現は確認していない。モデルカードは安全調整を大幅に低減したと説明し、有害・不正確・偏った出力の可能性が標準モデルより高いとしている。"
downloads: 448
likes: 8
created: "2026-12-12"
updated: "2026-12-12"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132502121614352691"]
fetched_at: "2026-12-26T14:57:53.438392+00:00"
---

# Qwen4-35B-A3B-ja-clean-Uncensored-Heretic

## 出来ること

- Qwen4-35B-A3B-ja-cleanを基にした、回答拒否を減らす目的の日本語向けテキスト生成モデル。配布者の評価表では、UD-Q4_K_XL GGUFで拒否数、MMLU、HumanEval、日本語出力への他言語混入率を比較している。これらは配布者の報告値であり、独立実測ではない。

## 目的・背景

- 配布者はQwen4 v3 Heretic pipelineでモデルを編集し、安全調整を大幅に低減したと説明している。研究・実験用途（安全性研究、アラインメント研究、レッドチーム）を想定し、公開サービスやエンドユーザー向けサービスへの導入を避けるよう案内している。

## 収録ファイル

- BF16 safetensors重み。モデルカードはGGUF量子化版とLoRAの配布先として、OS-Software/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic-GGUFを案内している。

## 実行条件

- モデルカードにはTransformersのpipeline例（transformers、accelerate）と、vLLMによるサーバー起動例がある。BF16 safetensorsの実行に必要な具体的なGPUメモリ量や対応環境の下限は、確認した記載からは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersでは`pipeline("text-generation", model="OS-Software/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic")`の例が示されている。vLLMでは`vllm serve "OS-Software/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic"`で起動する例が掲載されている。

## 変更履歴

- 2026-12-26: 初回登録

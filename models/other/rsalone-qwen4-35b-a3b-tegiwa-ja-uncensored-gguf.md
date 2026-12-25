---
name: "Qwen4-35B-A3B Tegiwa-JA uncensored GGUF（手際じゃ君）"
genre: "other"
url: "https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-GGUF"
model: "rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "日本語の外国語混入率と生成速度の改善値は作者の測定結果。独立した再現性確認はない。画像入力は記載された環境で十分に検証されていない。"
downloads: 10573
likes: 0
created: "2026-12-12"
updated: "2026-12-16"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133502652256555275"]
fetched_at: "2026-12-25T05:32:33Z"
---

# Qwen4-35B-A3B Tegiwa-JA uncensored GGUF（手際じゃ君）

## 出来ること

- ローカルで文章を生成するGGUFモデル。作者によると、元モデルと比べて日本語回答への外国語混入を抑え、複数のベンチマークで思考トークン数を削減した。97問×3回の評価で外国語を含む回答の割合は元モデル78.7%、本モデル16.8%だった。BigCodeBench-Hard、IFEval、HLEのスコア改善は統計的に確認されていない。拒否応答を抑える改変も含む。

## 目的・背景

- Qwen4-35B-A3Bを基に、拒否方向を除去したL4-35をさらにLoRAで学習した派生モデル。投稿者は複数のLLMによる日本語添削を利用したと説明している。GGUFカードはLoRAによる追加学習を明記している。

## 収録ファイル

- UD-Q4_K_XL（36.2 GB）、2分割のUD-Q8_K_XL（合計約62 GB）、Strata用MTP-Q8_0（約2 GB）、画像入力用mmproj-BF16（約0.9 GB）。2026-12-15にMTPを差し替えた。通常の重みは変更していないと作者は説明する。

## 実行条件

- 作者はllama.cppのde96f03でQ4の起動と日本語回答を確認。32 GBのGPUでは収まらないため、--cpu-moeでエキスパートをCPUメモリに配置する例を掲載。Q8のllama-server実行は未確認。Strata 0.2.32ではQ8の文章生成を確認したと記載。Strataでは対象モデルのGGUFからpackを再構築し、同リポジトリのMTPを使用する。

対応言語: 日本語の文章生成について作者が評価。その他の言語の対応範囲はこのGGUFカードでは明示されていない。（出典: https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-GGUF/blob/main/README.md）
日本語対応: 日本語生成を作者がllama.cppのQ4で確認。（出典: https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-GGUF/blob/main/README.md）

## 使い方

- Q4では `hf download rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored-GGUF Qwen4-35B-A3B-Tegiwa-JA-uncensored-UD-Q4_K_XL.gguf --local-dir tegiwa` で取得し、対応するllama.cppで `llama-server -m tegiwa/Qwen4-35B-A3B-Tegiwa-JA-uncensored-UD-Q4_K_XL.gguf -ngl 99 --cpu-moe -c 8192 --jinja` と起動する手順がある。推奨設定はtemperature 0.6、top_p 0.95、top_k 20、presence_penalty 1.5。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Qwen4-35B-A3B-ja-clean"
genre: "eval"
url: "https://huggingface.co/satost112/Qwen4-35B-A3B-ja-clean"
model: "satost112/Qwen4-35B-A3B-ja-clean"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "記載された評価結果はモデル公開者による測定報告であり、独立した再測定ではありません。記載された条件の範囲を超える性能は未確認です。"
downloads: 1086
likes: 14
created: "2026-12-08"
updated: "2026-12-11"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2130614935776322044"]
fetched_at: "2026-12-28T13:46:56.131543+00:00"
---

# Qwen4-35B-A3B-ja-clean

## 出来ること

- Qwen4-35B-A3Bを基に、日本語回答中の簡体字などの言語混入を抑える目的で調整されたテキスト生成モデル。モデルカードは、H200上の公開者測定で日本語300問中の簡体字混入を5件（1.7%）、pfgen-benchを0.7613と報告しています。

## 目的・背景

- 公開者は、日本語回答への中国語（簡体字）・ハングル・英単語断片の混入を抑え、日本語生成性能を高める目的で開発したと説明しています。元モデルの分布を通常の日本語位置で保ち、混入開始位置などを重点的に調整したとの説明もあります。これらはモデルカードにある公開者の説明です。

## 収録ファイル

- BF16形式のSafetensorsモデル（モデルカードでは33シャード）を配布。モデルカードにはApache License 2.0のLICENSEおよびNOTICE同梱との記載があります。

## 実行条件

- モデルカードはTransformers、vLLM、SGLangなどでの利用例を掲載し、Transformers例ではtransformersとaccelerate、vLLM例ではvLLMを使用しています。BF16版の推奨環境としてH100/H200等のデータセンターGPUを挙げています。必要VRAMはモデルカード上で本モデルについて明示されていません。

対応言語: モデルカードは日本語生成および日本語回答課題での評価を記載しています。その他の自然言語の対応範囲は明示されていません。（出典: https://huggingface.co/satost112/Qwen4-35B-A3B-ja-clean）
日本語対応: 日本語入力・生成を想定した派生モデルとして説明され、日本語課題で評価されています。（出典: https://huggingface.co/satost112/Qwen4-35B-A3B-ja-clean）

## 使い方

- モデルカードのTransformers例ではAutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedにモデルIDを指定して読み込み、チャットテンプレートを適用してgenerateで生成します。vLLM例ではモデルIDを指定してvllm serveを起動します。詳細なコードと設定は配布ページを参照してください。

## 変更履歴

- 2026-12-28: 初回登録

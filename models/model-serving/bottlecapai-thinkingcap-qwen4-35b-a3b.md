---
name: "ThinkingCap-Qwen4-35B-A3B"
genre: "model-serving"
url: "https://huggingface.co/bottlecapai/ThinkingCap-Qwen4-35B-A3B"
model: "bottlecapai/ThinkingCap-Qwen4-35B-A3B"
license: "apache-2.0"
downloads: 720
likes: 111
created: "2026-12-09"
updated: "2026-12-14"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:15:32Z"
---

# ThinkingCap-Qwen4-35B-A3B

## 出来ること

- 配布者は、ベースモデルのQwen4-35B-A3Bと比べて、推論の出力トークンを平均約29%削減し、平均正解率76.7%を維持したと報告しています。報告された評価では、ベースモデルの平均正解率は77.9%。ベンチマークごとの値には差があり、DeepSWEでは本モデルの正解率がベースより低い結果も示されています。画像・テキスト入力、推論強度の指定、ツール呼び出しに対応する利用例も掲載されています。これらは配布者の説明と評価結果であり、独立した実機検証ではありません。

## 目的・背景

- BottleCap AIは、難しい推論・エージェントタスクでベースモデルの性能を保ちつつ、推論時の出力を短くすることを目的として説明しています。評価条件として、NVIDIA H200およびB300、vLLM、ベンチマーク別のタスク数と複数seedでの実行を記載しています。

## 収録ファイル

- Hugging Faceページでは、BF16形式のSafetensorsモデルとして掲載されています。配布者は別途、同一チェックポイントのFP8、NVFP4、GGUF量子化版へのリンクも案内しています。

## 実行条件

- ページ記載のTransformers利用例はTransformers 5.26でテストしたとされ、Qwen参照tokenizer用にtrust_remote_code=Trueとtiktokenが必要です。vLLM利用には、モデル公開時のvllm/vllm-openai:qwen4イメージ、またはvLLM 0.36.0公開前のnightly buildが必要と記載されています。配布者の評価はH200/B300上で行われ、コンテキスト長は262,144 tokensに設定されています。実行可能なハードウェア要件全般はページ上で確定できません。ライセンスはベースモデルと同じApache 2.0と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ページのTransformers例では、AutoModelForImageTextToText.from_pretrained("bottlecapai/ThinkingCap-Qwen4-35B-A3B", dtype="bfloat16")でモデルを読み込み、AutoProcessor.from_pretrained("bottlecapai/ThinkingCap-Qwen4-35B-A3B", trust_remote_code=True)でprocessorを読み込みます。vLLMでは、vllm serve bottlecapai/ThinkingCap-Qwen4-35B-A3B --trust-remote-code --reasoning-parser qwen4 --enable-auto-tool-choice --tool-call-parser qwen4 の起動例が掲載されています。ページにはOpenAI互換のChat Completions APIによるテキスト・画像入力例とreasoning_effortの指定例もあります。

## 変更履歴

- 2026-12-15: 初回登録

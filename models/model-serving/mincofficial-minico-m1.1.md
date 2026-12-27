---
name: "Minico M1.1"
genre: "model-serving"
url: "https://huggingface.co/Mincofficial/Minico-M1.1"
model: "Mincofficial/Minico-M1.1"
license: "other"
flags: ["unverified"]
risk_notes: "投稿にあるMATH-500、IFEval、GSM8K、ツール呼び出しの評価値は、指定された本体モデルカードを取得できず照合できていない。配布版によって差があり得るとして、公式GGUFカードは本体のベンチマークがフル精度重みで測定されたと記載している。"
downloads: 42
likes: 3
created: "2026-12-25"
updated: "2026-12-25"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136966716219638162"]
fetched_at: "2026-12-27T04:44:36Z"
---

# Minico M1.1

## 出来ること

- LiquidAI/LFM2.5-350Mを基にした350M級のテキスト生成モデル。公式のGGUF配布カードではチャットテンプレートの `enable_thinking` を使って思考の有効・無効を切り替える手順が示されている。GGUF、MLX、ONNXの派生配布が案内され、ONNX版はTransformers.js／ONNX Runtime向け。

## 目的・背景

- Minico M1 1105を経た派生モデルとして公開されている。投稿者は、従来の複数段階の思考強度を単一の切り替えにしたと説明している。投稿記載のベンチマーク値は本体カードを確認できず、ここでは作者による未照合の報告として扱う。

## 収録ファイル

- 公式GGUF配布カードではQ4_K_M（229 MB）、Q6_K（293 MB）、Q8_0（379 MB）、F16およびBF16（各711 MB）を掲載。ONNX配布カードではq8（510 MB）、q4（294 MB）、fp32（1,451 MB）を掲載。別途MLX配布も案内されている。

## 実行条件

- GGUFはllama.cppでの実行例があり、カード記載の例では `llama-server -hf Mincofficial/Minico-M1.1-GGUF:Q8_0 --jinja` を使用する。思考を無効にする例は `--chat-template-kwargs '{"enable_thinking":false}'` を追加する。ONNXはTransformers.js／ONNX Runtime向けで、WebGPUを指定した実行例がある。必要なメモリ量や全環境での速度は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- GGUFではllama.cppのチャットテンプレートを使うため `--jinja` を指定する。ONNXの公式例では `AutoTokenizer` と `AutoModelForCausalLM` を読み込み、`apply_chat_template` に `enable_thinking: false` を渡して生成する。作者はONNXカード上でブラウザー内WebGPU実行を案内している。

## 変更履歴

- 2026-12-27: 初回登録

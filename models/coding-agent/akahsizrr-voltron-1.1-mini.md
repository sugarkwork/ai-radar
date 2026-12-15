---
name: "Voltron-1.1 Mini"
genre: "coding-agent"
url: "https://huggingface.co/Akahsizrr/voltron-1.1-mini"
model: "Akahsizrr/voltron-1.1-mini"
license: "other"
downloads: 1914
likes: 100
created: "2026-11-23"
updated: "2026-11-23"
flags: ["unverified"]
risk_notes: "実機での動作・必要VRAMは未確認。モデルカードは`trust_remote_code=True`を指定する手順を示している。ベンチマーク値は配布者による評価報告で、独立実測ではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ren_ai_coach/status/2127581620395811261"]
fetched_at: "2026-12-15T08:00:40.961645+00:00"
---

# Voltron-1.1 Mini

## 出来ること

- 配布者は、数学・オリンピック問題、Pythonおよび競技プログラミング、指示追従向けのモデルと説明している。モデルカードにはAIME 2026、HumanEval、LiveCodeBench、IFEval、GPQA Diamondの評価値が掲載されている。これらは配布者の報告値で、独立検証結果ではない。

## 目的・背景

- 配布者によると、LiquidAI/LFM3-1.7Bを基盤にVoltron-1 Miniを経たモデルで、Policy Temperature Optimisation（PTO）による追加学習を行った。技術報告と論文は今後公開予定と記載されている。

## 収録ファイル

- モデルカードのファイル一覧には、BF16の`model.safetensors`、設定・トークナイザー関連ファイル、カスタム実装ファイル（`configuration_lfm3.py`、`modeling_lfm3.py`、`lfm3_conv.py`）、`chat_template.jinja`がある。配布者記載のストレージ使用量は4,000,750,059 bytes。

## 実行条件

- モデルカードはTransformersとvLLMでの利用例を掲載し、Transformersの例では`transformers`と`accelerate`、vLLMの例では`vllm`の導入を案内している。モデルカード記載の最大コンテキスト長は262,144 tokens。BF16形式で、実際に必要なVRAMや対応する環境の詳細は明記されていない。Transformers利用例では`trust_remote_code=True`が必要とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersの例では`AutoTokenizer.from_pretrained`と`AutoModelForCausalLM.from_pretrained`にモデルID `Akahsizrr/voltron-1.1-mini`を指定し、チャットテンプレートを適用して`model.generate`を実行する。vLLMの例は`pip install vllm`後に`vllm serve Akahsizrr/voltron-1.1-mini --dtype bfloat16 --trust-remote-code`でサーバーを起動し、OpenAI互換のChat Completions APIに接続する。これは配布元モデルカードに記載された手順で、実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録

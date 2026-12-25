---
name: "Voltron-1.3 Mini"
genre: "other"
url: "https://huggingface.co/Akahsizrr/voltron-1.3-mini"
model: "Akahsizrr/voltron-1.3-mini"
license: "other"
flags: ["unverified"]
risk_notes: "投稿は1.2比の改善と1.4の開発に言及しているが、指定配布先は1.3 Mini。性能値は配布者の報告であり独立検証は未実施。ライセンスはカードにLFM Open Licenseと記載されるが、この配布ツリーに独立したLICENSEファイルは見当たらず、具体的な利用条件は未確定。"
downloads: 1130
likes: 27
created: "2026-12-12"
updated: "2026-12-12"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2133589285236519230"]
fetched_at: "2026-12-25T02:04:36Z"
---

# Voltron-1.3 Mini

## 出来ること

- テキスト生成とチャット向けのモデル。配布者は競技プログラミング、数学、科学の質問応答、指示追従を用途として挙げている。BF16・thinking有効・16K出力予算での報告値はHumanEval pass@1 95.12%、MATH-500 94.40%、LiveCodeBench test6 pass@1 38.97%、IFEval strict pass@1 92.75%。AIME 2026の57.50%は推奨サンプリング設定での報告値。

## 目的・背景

- LiquidAI/LFM3-1.7B系を基にしたVoltronシリーズの1.3版。カードによるとLfm3ForCausalLMの24層構成で、有効パラメータは約17.3億。1.2版との比較表を掲載している。

## 収録ファイル

- 配布ツリーにはmodel.safetensors（3.98 GB）、config.json、generation_config.json、tokenizer.json、tokenizer_config.json、chat_template.jinja、configuration_lfm3.py、lfm3_conv.py、modeling_lfm3.py、README.md、benchmark_chart.png、eval_results等がある。

## 実行条件

- カードのTransformers例はPyTorch 2.5以上、Transformers 5.0以上、safetensors、huggingface_hub、accelerateを使用。vLLMの例はBF16、最大モデル長16384。重みの容量は約3.98 GBで、実行時のメモリ必要量は入力長等で変わる。例ではtrust_remote_codeを有効にするため、実行前に配布コードの内容を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersで対象IDのAutoTokenizerとAutoModelForCausalLMを読み込み、apply_chat_templateでメッセージを整形してgenerateを呼ぶ手順がある。vLLMでは `vllm serve Akahsizrr/voltron-1.3-mini --dtype bfloat16 --trust-remote-code --max-model-len 16384` の例を掲載。

## 変更履歴

- 2026-12-25: 初回登録

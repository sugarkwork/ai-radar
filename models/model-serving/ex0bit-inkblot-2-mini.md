---
name: "Inkblot-2-mini"
genre: "model-serving"
url: "https://huggingface.co/Ex0bit/Inkblot-2-mini"
model: "Ex0bit/Inkblot-2-mini"
license: "apache-2.0"
downloads: 1941
likes: 82
created: "2026-11-26"
updated: "2026-11-27"
flags: ["unverified"]
risk_notes: "ベンチマークは配布者が記載した固定公開スライス（n=32〜300）での結果で、独立した第三者による再現は未実施とREADMEに記載。大規模な一般性能を示すものではない。モデルロード例は記載されているが、この確認では実行・実用性を検証していない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2126205331336540188"]
fetched_at: "2026-12-15T08:32:38.993264+00:00"
---

# Inkblot-2-mini

## 出来ること

- Hugging Faceモデルカードは、Inkblot-2-miniをThinking MachinesのInkling-2-Miniを編集したチェックポイントと説明し、Transformersでのテキスト生成・画像入力例と、vLLM/SGLangでサーバーとして起動する例を掲載しています。配布者のベンチマーク報告では、DeepScaleR-Testの4-pass結果は45/64（70.3%）、LiveCodeBench v6は13/32（40.6%）、GSM8Kの4-passは123/128（96.1%）です。これらは配布者の評価報告であり、独立実測とは区別してください。

## 目的・背景

- 配布者は、Inkling-2-Miniの既定3-passを4-passにした際に生じる反復ループ等の不安定さを抑えるため、ループ制御・ルーティング重みを調整したと説明しています。モデルカードは327個のBF16/FP32テンソルを編集し、専門家重みと視覚重みは変更していないと記載。元投稿には326個とありますが、モデルカードおよび作者リポジトリのREADMEの327個を採用し、差異は投稿の数値として扱いません。効果の数値は配布者自身の報告です。

## 収録ファイル

- モデルページにはsafetensors重み、設定・トークナイザー・チャットテンプレート等のファイルが掲載されています。モデルカードの説明では総パラメータ数は26,386,412,544です。

## 実行条件

- モデルカードはTransformersでAutoTokenizerとInkling2LoopForCausalLMを使う例を示し、dtype=torch.bfloat16、device_map="auto"、experts_implementation="grouped_mm"を指定しています。4-pass推論にはrse_looperのLoopConfigとinstall_midstack_loop_forwardを使う例があります。GPUメモリ等の必要量は確認した資料で明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例に従い、transformersからAutoTokenizerとInkling2LoopForCausalLMを読み込み、AutoTokenizer.from_pretrained("Ex0bit/Inkblot-2-mini")およびInkling2LoopForCausalLM.from_pretrained("Ex0bit/Inkblot-2-mini", dtype=torch.bfloat16, device_map="auto", experts_implementation="grouped_mm").eval()でロードします。任意の4-pass設定はinstall_midstack_loop_forward(model, LoopConfig(num_passes=4))です。これは資料掲載の手順であり、実行確認済みではありません。

## 変更履歴

- 2026-12-15: 初回登録

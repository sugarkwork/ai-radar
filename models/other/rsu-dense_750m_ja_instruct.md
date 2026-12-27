---
name: "Dense_750M_ja_instruct"
genre: "other"
url: "https://huggingface.co/rsu/Dense_750M_ja_instruct"
model: "rsu/Dense_750M_ja_instruct"
license: "apache-2.0"
downloads: 164
likes: 1
created: "2026-12-13"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "モデルカードでは重みをApache 2.0とする一方、同じ記述に「非商用限定」とあり、利用条件が矛盾している。適用される利用条件は要確認。学習工程・GPU条件・品質に関する記述はモデル作者の説明であり、独立検証済みではない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2132046773409698049"]
fetched_at: "2026-12-27T10:31:00+09:00"
---

# Dense_750M_ja_instruct

## 出来ること

- 約7.47億パラメータの日本語対話・指示応答モデル。モデルカードには日本語の質問応答例と、Transformersでチャット生成するコード例が掲載されている。最大系列長は1,024トークンと記載。

## 目的・背景

- 作者は、単一のRTX 4060 Ti 8GBでベースモデルを20Bトークンから事前学習し、1Bトークンの継続事前学習と日本語SFT、自己生成候補を使ったRFTを行ったと説明している。これらの学習工程および品質に関する主張は作者による説明。

## 収録ファイル

- Safetensors形式、BF16、モデルサイズ0.7B paramsとHugging Face上に表示されている。

## 実行条件

- モデルカードの例ではPyTorchとTransformersを使い、AutoTokenizerおよびAutoModelForCausalLMで読み込む。作者はLlamaForCausalLM互換と記載。推論プロバイダーにはデプロイされていない旨が表示されている。

対応言語: モデルカードは日本語の対話・指示応答を目的として説明し、日本語の入出力例を掲載。その他の自然言語の対応範囲は明記されていない。（出典: https://huggingface.co/rsu/Dense_750M_ja_instruct）
日本語対応: 日本語の入力と日本語での応答例をモデルカードに掲載。（出典: https://huggingface.co/rsu/Dense_750M_ja_instruct）

## 使い方

- Transformersの例では `AutoTokenizer.from_pretrained("rsu/Dense_750M_ja_instruct")` と `AutoModelForCausalLM.from_pretrained(...)` で読み込み、`apply_chat_template` で入力を整形して `generate` を実行する。作者はvLLMおよびSGLangでのサーバー起動例も掲載している。

## 変更履歴

- 2026-12-27: 初回登録

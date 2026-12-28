---
name: "Minico M2.1 (1.7B)"
genre: "other"
url: "https://huggingface.co/Mincofficial/Minico-M2.1-1.7B"
model: "Mincofficial/Minico-M2.1-1.7B"
license: "other"
downloads: 82
likes: 15
created: "2026-12-24"
updated: "2026-12-27"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2137517807877111852"]
fetched_at: "2026-12-28T16:25:44Z"
---

# Minico M2.1 (1.7B)

## 出来ること

- Minico M2.1は、推論時の思考量をlow、medium（既定）、highから指定できる1.7Bモデル。作者の説明では、思考中にトークン数を自己推定し、設定に応じて回答をまとめるよう学習されている。Hugging FaceのモデルカードにはTransformersでの利用例と、GGUF、Apple silicon向けMLX、ブラウザー向け4-bit ONNX版への案内がある。

## 目的・背景

- 作者は、長い推論によるトークン消費や上限到達を抑えながら回答性能を保つことを目的として説明している。モデルカード記載の591問・8ベンチマークの作者評価では、medium設定は32k上限で平均72.2、LFM3-1.7Bは73.4、回答あたりの平均トークン数はそれぞれ5,070と8,683。16k上限の比較ではmediumが70.7、LFM3-1.7Bが63.8と報告されている。これらは作者による評価報告であり、独立した再現確認ではない。カードには、AIMEとGPQAの問題がM2の開発時にも使われたこと、モデルごとにチャットテンプレートや推奨設定が異なることも記載されている。

## 収録ファイル

- 指定リポジトリはSafetensors形式のBF16モデルとして掲載されている。作者は別リポジトリとしてGGUF、MLX 4-bit・8-bit・bf16、4-bit ONNX版を案内している。

## 実行条件

- モデルカードのTransformers例では、LFM3対応のTransformersが必要で、作者はTransformers 5.27.1とPyTorch 2.15.0で実行したと記載。生成例はbf16、medium設定、max_new_tokens=16384を使用する。古いTransformersでtrust_remote_code=Trueを使う経路は作者も未テストとしている。high設定は長い生成上限を要し、学習された終了目安は厳密な停止上限ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例に沿って、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedでモデルを読み込み、apply_chat_templateにreasoning_effort="medium"を指定して入力を整形し、model.generateで生成する。付属のchat_template.jinjaを維持するよう作者が案内している。

## 変更履歴

- 2026-12-28: 初回登録

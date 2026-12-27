---
name: "FastPAN2"
genre: "video-gen"
url: "https://huggingface.co/IFM/FastPAN2"
model: "IFM/FastPAN2"
license: "apache-2.0"
downloads: 158
likes: 27
created: "2026-10-27"
updated: "2026-12-02"
flags: ["unverified"]
risk_notes: "性能比較と既知の制約はモデル提供者のモデルカードに記載された評価結果で、独立検証は未確認です。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/toyxyz3/status/2131547985276555716"]
fetched_at: "2026-12-27T13:59:58Z"
---

# FastPAN2

## 出来ること

- テキストからの動画生成と、入力画像を最初のフレームに使う画像から動画への生成に対応するとモデルカードに記載されています。記載された設定は1248×704、24 fps、5〜20秒です。モデルカード掲載の評価では、テキスト動画生成は教師モデルより動きが少なく、画像動画生成は開始時に入力画像から大きく変化する場合があるとされています。これらの評価は提供者による報告です。

## 目的・背景

- PAN2を教師モデルとする8ステップの蒸留モデル。モデルカードによると、VSA2のブロックスパース注意機構を使い、128トークンタイル、疎性90%で推論します。提供者は、教師モデルの50ステップ推論に対して8回のTransformer呼び出しで生成する構成と説明しています。

## 収録ファイル

- モデルカードには、BF16形式、12シャード、約60 GBのstudent transformerと、サンプラーおよび注意機構の設定を格納する fastvideo_inference.json が記載されています。

## 実行条件

- モデルカードのFastVideo利用手順では、Blackwell GPU（B200、GB200、B300、sm_100a / sm_103a）が必要とされています。モデルカードには、モデル重みの型はBF16、パラメータ数は30Bと表示されています。別経路としてDiffusersの例も載っていますが、同カードはDiffusersのPAN2パイプラインではこのstudentを実行できないと説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのDiffusers例では `pip install -U diffusers transformers accelerate` の後、`DiffusionPipeline.from_pretrained("IFM/FastPAN2", dtype=torch.bfloat16, device_map="cuda")` で読み込み、promptを渡して生成します。FastVideo例では `VideoGenerator.from_pretrained("IFM/FastPAN2", num_gpus=1, text_encoder_cpu_offload=True)` で読み込み、`generate_video` に構造化JSON形式のcaption、解像度、フレーム数、出力先などを指定します。FastVideo経路では `num_inference_steps`、`guidance_scale`、negative promptを渡さないようモデルカードが案内しています。

## 変更履歴

- 2026-12-27: 初回登録

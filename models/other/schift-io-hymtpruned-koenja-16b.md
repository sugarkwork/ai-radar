---
name: "HYMTPruned-KOENJA-16B"
genre: "other"
url: "https://huggingface.co/schift-io/HYMTPruned-KOENJA-16B"
model: "schift-io/HYMTPruned-KOENJA-16B"
license: "apache-2.0"
downloads: 72
likes: 0
created: "2026-12-12"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "chrF評価と容量・実行条件はモデルカードに記載された作者情報で、独立検証ではない。Quick Startはtrust_remote_code=Trueを指定しているため、利用前に取得コードを確認すること。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131714174329721274"]
fetched_at: "2026-12-27T09:45:02Z"
---

# HYMTPruned-KOENJA-16B

## 出来ること

- 韓国語・英語・日本語間の6方向（ko↔en、ko↔ja、en↔ja）の翻訳用MoEモデル。モデルカード掲載の作者評価では、Google FLEURSの40件ずつ、計240訳をgreedy decodingで評価し、chrF値を比較している。

## 目的・背景

- 作者は、対象言語以外向けの専門家を削減し、韓国語・英語・日本語の翻訳データで再調整したと説明している。モデルカードでは総パラメータ数を30.50Bから15.87B、BF16容量を61.0GBから31.7GBと記載。これらは作者の記載値。

## 収録ファイル

- Hugging FaceのモデルリポジトリにSafetensors形式のモデルファイルを掲載。モデルカードではBF16容量を31.7GB、FP8/Q4容量を推定値として記載し、Q4を約8.5GBとしている。

## 実行条件

- モデルカード記載の目安はBF16で単一48GB GPU、FP8/INT8で24GB GPU、4-bitで12〜16GB GPU。TransformersとAccelerateを使う例を掲載。Quick Startはtrust_remote_code=Trueを指定している。

対応言語: 韓国語・英語・日本語。対応方向はko↔en、ko↔ja、en↔ja。（出典: https://huggingface.co/schift-io/HYMTPruned-KOENJA-16B）
日本語対応: 日本語を含む翻訳に対応。韓国語・英語・日本語間の6方向が対象で、それ以外の言語は対象外とモデルカードに記載。（出典: https://huggingface.co/schift-io/HYMTPruned-KOENJA-16B）

## 使い方

- モデルカードのQuick Startでは、AutoTokenizerとAutoModelForCausalLM.from_pretrainedでモデルを読み込み、tokenizer.apply_chat_templateで翻訳指示を作成し、generateを実行する。ページ上部のTransformers例にはtranslation pipelineの例もあるが、Transformers v5ではtranslation pipelineが非対応との注意がある。

## 変更履歴

- 2026-12-27: 初回登録

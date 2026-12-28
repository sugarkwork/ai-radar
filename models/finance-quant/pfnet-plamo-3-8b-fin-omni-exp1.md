---
name: "PLaMo-3-8B-Fin-Omni-exp1"
genre: "finance-quant"
url: "https://huggingface.co/pfnet/plamo-3-8b-fin-omni-exp1"
model: "pfnet/plamo-3-8b-fin-omni-exp1"
license: "other"
flags: ["unverified"]
risk_notes: "PFNは実験的なモデルと位置づけ、数値や事実の誤り、幻覚、一般画像理解や音声認識の課題を記載している。金融評価の結果は作者による報告で、独立検証ではない。重要な判断に使う場合は一次資料との照合が必要。"
downloads: 189
likes: 1
created: "2026-12-09"
updated: "2026-12-09"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/_mhirano/status/2130572796946518063"]
fetched_at: "2026-12-28T20:27:38Z"
---

# PLaMo-3-8B-Fin-Omni-exp1

## 出来ること

- PFNのモデルカードでは、金融分野向けの実験的なオムニモーダルモデルで、テキスト・画像・音声を入力できると説明されている。公式Tech Blogは0.8B版と8B版をPLaMoコミュニティライセンスで公開したと記載。

## 目的・背景

- PFNの説明によると、金融書類の表やグラフ、スキャン画像、録音などをテキスト化せずに扱うことを目指した試作。公式ブログ掲載の評価では、日本語金融書類の読み取りや一部の音声認識に結果を報告する一方、一般画像理解、音声での知識問題、金融知識の保持などの課題も挙げている。これらの数値・評価は作者による報告。

## 収録ファイル

- Hugging Faceの8Bモデル配布ページ。モデルカードはPLaMo-3 tokenizerのtokenizer.jsonlとtokenization_plamo.pyに言及している。

## 実行条件

- モデルカード記載の要件はPython 3.10以上、NumPy 1.26.4以上、Numba、PyTorch 2.6.0以上、torchaudio、Transformers 5.0.0以上、Accelerate、Pillow、SoundFile。BF16でのロード例を掲載。必要なGPUメモリ量は確認できた資料に明記なし。

対応言語: モデルカードは言語をJapaneseと記載。PFNブログの音声評価表には日本語ベンチマークに加えて英語のLibriSpeechとAMI IHMも掲載されている。その他の言語の対応範囲は確認できた資料から確定できない。（出典: https://huggingface.co/pfnet/plamo-3-8b-fin-omni-exp1）
日本語対応: 日本語対応あり。モデルカードに日本語と明記され、テキスト・画像・音声入力の例にも日本語の指示例がある。（出典: https://huggingface.co/pfnet/plamo-3-8b-fin-omni-exp1）

## 使い方

- 公式モデルカードの例では、AutoProcessorとAutoModelForCausalLMをtrust_remote_code=Trueでロードし、processor.apply_chat_templateで会話形式を整え、processorへテキスト・画像・音声を渡してmodel.generateを実行する。Transformersのほか、vLLMやSGLangの起動例も掲載。

## 変更履歴

- 2026-12-28: 初回登録

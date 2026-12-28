---
name: "PLaMo-3-0.8B-Fin-Omni-exp1"
genre: "finance-quant"
url: "https://huggingface.co/pfnet/plamo-3-0.8b-fin-omni-exp1"
model: "pfnet/plamo-3-0.8b-fin-omni-exp1"
license: "other"
downloads: 228
likes: 2
created: "2026-12-09"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "実験的モデル。PFNの評価報告では、一般画像ベンチマークの多くで同規模の最新VLMに届かず、読み上げ音声の認識は音声認識専用モデルに届いていない。推論ありでは音声認識の誤り率が上がり、金融系テキスト評価の一部もベースモデルから低下したとされる。これらはPFNによる評価報告で、独立実測ではない。必要なGPUメモリの具体値はモデルカードに記載を確認できない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/_mhirano/status/2130572796946518063"]
fetched_at: "2026-12-28T20:28:09Z"
---

# PLaMo-3-0.8B-Fin-Omni-exp1

## 出来ること

- テキストに加えて画像と音声を入力できる金融分野向けの実験モデル。モデルカードには、テキストでの質問、画像内の表の読み取り、音声の文字起こしを行うTransformers利用例がある。PFN公式記事は日本語金融書類のページ書き起こし、表セル読み取り、数値質問応答や音声認識について評価結果を報告している。

## 目的・背景

- PFNは、金融業務の書類や録音をテキスト化してからLLMへ渡す際に生じる表構造・数値の崩れ、費用、速度、閉域運用の課題を背景として、画像・音声を直接入力できる金融特化モデルを試作したと説明している。0.8B版はPLaMo-3-0.8B-Fin-Instructを基盤に画像・音声エンコーダを接続した構成。

## 収録ファイル

- モデルカードではSafetensors形式のモデルと、PLaMo-3 tokenizerのtokenizer.jsonlおよびtokenization_plamo.pyを案内している。

## 実行条件

- モデルカード記載の依存関係はPython 3.10以上、NumPy 1.26.4以上、Numba、PyTorch 2.6.0以上、torchaudio、Transformers 5.0.0以上、Accelerate、Pillow、SoundFile。直接読み込み例はtrust_remote_code=True、bfloat16、device_map="auto"を指定する。必要なGPUメモリの具体値は確認できない。

対応言語: モデルカードのLanguage(s)欄はJapanese。PFN記事は日本語・英語の音声認識データを学習に含むと記載している。その他の自然言語の機能別対応範囲は資料から確認できない。（出典: https://huggingface.co/pfnet/plamo-3-0.8b-fin-omni-exp1）
日本語対応: モデルカードはJapaneseを言語として記載し、日本語でのテキスト質問、画像質問、音声文字起こしの例を掲載。PFN記事は日本語と英語の音声認識データを学習に使用したと説明している。（出典: https://huggingface.co/pfnet/plamo-3-0.8b-fin-omni-exp1）

## 使い方

- TransformersのAutoProcessor.from_pretrainedとAutoModelForCausalLM.from_pretrainedでモデルを読み込み、processor.apply_chat_templateで会話形式を作成して、テキスト・画像・音声をprocessorに渡しmodel.generateで応答を生成する例がモデルカードに掲載されている。推論ありはenable_thinking=Trueを指定。PFN記事は書き起こし、OCR、音声認識で推論なしの利用を推奨している。

## 変更履歴

- 2026-12-28: 初回登録

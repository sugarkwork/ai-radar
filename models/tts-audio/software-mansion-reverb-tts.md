---
name: "Reverb-TTS"
genre: "tts-audio"
url: "https://huggingface.co/software-mansion/Reverb-TTS"
model: "software-mansion/Reverb-TTS"
license: "cc-by-nc-4.0"
downloads: 24842
likes: 165
created: "2026-10-01"
updated: "2026-12-03"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2132702699271377322"]
fetched_at: "2026-12-26T11:15:09Z"
---

# Reverb-TTS

## 出来ること

- 参照音声とその書き起こしを使い、参照話者の声質などを反映した音声を生成するゼロショット音声クローニング対応のTTSモデル。モデルカードでは、英語・ドイツ語・フランス語・スペイン語・イタリア語・ポーランド語・ポルトガル語の7言語に対応し、参照音声は3〜20秒のクリーンな音声を想定すると説明している。日本語は対応言語に含まれず、他言語や他の文字体系の入力は予測不能な出力になると記載。

## 目的・背景

- 作者によると、OmniVoiceを基に蒸留を伴う層の枝刈り、7言語での教師あり再学習、選好ランキングを用いた自動判定器による反復DPOを行って作成した。作者はモデルを297Mパラメータと説明している。これらの作成経緯と性能値はモデルカードに記された作者側の説明・評価であり、独立検証済みの結果ではない。

## 収録ファイル

- PyTorch用safetensorsのfp32、fp16、int8、int8a8、int4各重みと、Apple GPU向けMLX、Android GPU向けVulkan、Qualcomm NPU向けQNNのExecuTorchプログラムを掲載。16種のプリセット音声も収録。

## 実行条件

- Pythonパッケージ `reverb-tts` を利用する例を掲載。モデルカードは、ExecuTorchの対応先としてApple GPU、Android GPU、Qualcomm NPUと精度形式を記載している。ブラウザデモはWebGPU対応ブラウザ（例: ChromeまたはEdge）が必要。

対応言語: 音声合成のテキスト入力に英語、ドイツ語、フランス語、スペイン語、イタリア語、ポーランド語、ポルトガル語をサポート。参照話者の声はこれらの言語間でも使用できると作者が説明。（出典: https://huggingface.co/software-mansion/Reverb-TTS）
日本語対応: 日本語対応の記載はなく、作者は対応言語を7言語に限定し、それ以外の言語や文字体系では出力が予測不能と説明。（出典: https://huggingface.co/software-mansion/Reverb-TTS）

## 使い方

- 基本例は `pip install reverb-tts` の後、`from reverb_tts import TTS`、`TTS.from_pretrained("software-mansion/Reverb-TTS")` で読み込み、`tts.preset_voice("en_male_narrator_1")` と `tts.generate(text, voice, language="en")` で音声を生成する。音声クローニングでは `tts.voice("reference.wav", "参照音声の正確な書き起こし", language="en")` を使う。文章中の数値・日付・単位等は読み上げ形に正規化する必要があり、パッケージ経由ではVerbalisを既定で実行すると説明。

## 変更履歴

- 2026-12-26: 初回登録

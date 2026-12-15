---
name: "Cohere Transcribe 2 Nano"
genre: "tts-audio"
url: "https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano"
model: "CohereLabs/cohere-transcribe-2.0-nano"
license: "apache-2.0"
downloads: 22559
likes: 572
created: "2026-12-04"
updated: "2026-12-14"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:19:04Z"
---

# Cohere Transcribe 2 Nano

## 出来ること

- Cohere Labsのモデルカードによると、450Mパラメータの音声認識モデルで、音声の文字起こし、言語の自動検出または指定、逐語（フィラーや繰り返しを保持）・整文モード、単語単位のタイムスタンプ、既存テキストの強制アラインメントに対応する。音声はファイル、URL、16 kHzモノラル配列で入力でき、長さが35秒を超える音声は無音区間で分割して処理する。

## 目的・背景

- 公式モデルカードは、本モデルをCohere Transcribe 2の小型版として説明し、14言語で学習したオープンウェイトの音声認識モデルとして公開している。性能比較はモデル提供者が記載したベンチマーク結果であり、独立した実測結果として扱わない。

## 収録ファイル

- Hugging Faceモデルリポジトリでモデルカードとモデルファイルを公開。ライセンス表記はApache 2.0。

## 実行条件

- モデルカード記載のTransformersネイティブ対応はv5.27.0以降、Python 3.11以降。依存関係は transformers[torch,audio]>=5.27.0。

対応言語: 音声認識の入力言語は14言語：英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語（標準中国語）、日本語、韓国語、ベトナム語、アラビア語。（出典: https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano）
日本語対応: 音声認識の入力として日本語に対応。公式手順では言語コード ja を指定可能。（出典: https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano）

## 使い方

- 公式モデルカード記載の基本手順は、依存関係をインストールし、AutoProcessor.from_pretrained("CohereLabs/cohere-transcribe-2.0-nano") と AutoModelForSpeechSeq2Seq.from_pretrained(..., device_map="auto") で読み込む。次にprocessor.apply_transcription_request(audio, language="en")で入力を準備し、model.generate(**inputs)で文字起こし、processor.decode(...)で結果を得る。languageには14言語のコードまたはNoneを指定できる。これは公式資料の手順の記載であり、ここで実機動作を独立検証したものではない。

## 変更履歴

- 2026-12-15: 初回登録

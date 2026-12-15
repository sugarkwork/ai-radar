---
name: "Cohere Transcribe 2"
genre: "other"
url: "https://huggingface.co/CohereLabs/cohere-transcribe-2.0"
model: "CohereLabs/cohere-transcribe-2.0"
license: "apache-2.0"
downloads: 29947
likes: 1043
created: "2026-12-04"
updated: "2026-12-14"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:20:10Z"
---

# Cohere Transcribe 2

## 出来ること

- Cohereの公式モデルカードによると、2Bパラメータの音声認識モデル。音声から文字起こしし、発話言語の自動検出、単語単位のタイムスタンプ、既存の文字起こしへの強制アラインメントに対応する。verbatimではフィラーや繰り返しを残し、cleanでは省略する。

## 目的・背景

- Cohere Transcribeの後継として公開されたオープンウェイトの音声認識モデル。小型版のCohere Transcribe 2 Nano（450Mパラメータ）も案内されている。性能比較はモデル提供者の記載で、独立検証ではない。

## 収録ファイル

- モデルカードにモデル構成と利用例が掲載されている。ライセンスはApache 2.0。

## 実行条件

- 公式カード記載ではTransformers v5.27.0以降とPython 3.11以降が必要。依存関係の導入例は `pip install "transformers[torch,audio]>=5.27.0"`。

対応言語: 音声認識の対象として英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語、ギリシャ語、オランダ語、ポーランド語、中国語（普通話）、日本語、韓国語、ベトナム語、アラビア語の14言語を記載。（出典: https://huggingface.co/CohereLabs/cohere-transcribe-2.0）
日本語対応: 日本語音声の認識に対応。日本語のタイムスタンプは単語単位ではなくトークン単位。（出典: https://huggingface.co/CohereLabs/cohere-transcribe-2.0）

## 使い方

- 公式カードの例では `AutoProcessor.from_pretrained("CohereLabs/cohere-transcribe-2.0")` と `AutoModelForSpeechSeq2Seq.from_pretrained(..., device_map="auto")` で読み込む。`processor.apply_transcription_request(audio, language="en")` で入力を作り、`model.generate(**inputs)` の出力をprocessorでデコードする。音声はファイルパス、URL、16 kHzモノラル配列、またはそれらのリストで指定できる。35秒を超える音声は静かな区間で自動分割されると説明されている。

## 変更履歴

- 2026-12-15: 初回登録

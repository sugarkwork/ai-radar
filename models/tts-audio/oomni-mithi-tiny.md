---
name: "Mithi Tiny"
genre: "tts-audio"
url: "https://huggingface.co/Oomni/mithi-tiny"
model: "Oomni/mithi-tiny"
license: "apache-2.0"
downloads: 1106
likes: 14
created: "2026-11-28"
updated: "2026-11-29"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/harsh_sing92487/status/2134016246492573866"]
fetched_at: "2026-12-23T08:12:36Z"
---

# Mithi Tiny

## 出来ること

- テキストから24 kHzのモノラル音声を生成する小型TTSモデル。SatvikとCharviの2音声を選択できる。作者によると13.2Mパラメータで、圧縮済み重みは9.9 MB。投稿にある18M版は本リポジトリでは確認できない。自然さや発音には制約があり、作者は公開済みの自動評価・人間による聴取評価がないと説明している。

## 目的・背景

- 端末上での音声合成を想定し、CPUでも実行できると作者が説明している。モデルカードは商用利用を含む利用を認め、Apache-2.0ライセンスとクレジットの保持を求めている。

## 収録ファイル

- run.pyはCLIとPython API、config.jsonは設定、*.safetensorsは重み、chars.jsonは文字テーブル。onnx/はブラウザデモ用、LICENSEはライセンス。

## 実行条件

- Python 3.10以降。torch>=2.4、transformers>=5.0、safetensors>=0.4、numpy>=1.26、soundfile>=0.12、misaki[en]>=0.9.4、espeakng-loader>=0.2.4、phonemizer-fork>=3.3.2、spacy>=3.8、num2words>=0.5とspaCyのen_core_web_smを使用。GPUがあれば使用し、CPU指定も可能。

対応言語: TTS出力はヒンディー語、英語、ベンガル語、グジャラート語、カンナダ語、マラヤーラム語、マラーティー語、オディア語、パンジャーブ語、タミル語、テルグ語。モデルカード記載。（出典: https://huggingface.co/Oomni/mithi-tiny）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順ではhuggingface_hubを導入し、`hf download Oomni/mithi-tiny --local-dir mithi-tiny`で取得する。依存パッケージとspaCyモデルを導入後、モデルのディレクトリで `python run.py --device cpu --threads 4 --lang hi --voice satvik --text "आज मौसम कितना अच्छा है!" --out hindi_cpu.wav` を実行する。Pythonでは `from run import Mithi` で読み込み、`synthesize` と `save` を使う。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Mithi v1 Flash"
genre: "tts-audio"
url: "https://huggingface.co/Oomni/mithi-v1-flash"
model: "Oomni/mithi-v1-flash"
license: "apache-2.0"
downloads: 1040
likes: 81
created: "2026-11-07"
updated: "2026-11-11"
flags: ["unverified"]
risk_notes: "モデルカードによると自動評価スコアおよび人手の聴取評価（MOS）は未公開。速度の数値は作者によるCPU測定値で、独立検証ではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2120722501852426400"]
fetched_at: "2026-12-15T07:56:16Z"
---

# Mithi v1 Flash

## 出来ること

- テキストから音声を合成するモデル。モデルカードは11言語（ヒンディー語、英語、ベンガル語、グジャラート語、カンナダ語、マラヤーラム語、マラーティー語、オディア語、パンジャーブ語、タミル語、テルグ語）、Satvik（男性）とCharvi（女性）の2音声、24 kHzモノラル出力を記載。モデルカード記載の制限として、抑揚や感情表現は人間の自然な発話より平坦で、固有名詞や借用語などを誤読する場合がある。

## 目的・背景

- 作者は小型のインド諸言語向け音声合成モデルとして公開し、Maya2-native、Kokoro-82M、indic-bertなどを構成要素として挙げている。モデルカード上ではApache-2.0で、商用プロジェクトでの利用も許可されると説明している。

## 収録ファイル

- モデルカードのファイル一覧には、推論スクリプト inference.py、Pythonパッケージ mithi_tts、requirements.txt、config.json、safetensors形式の重み、サンプル音声とテキストがある。

## 実行条件

- モデルカード記載ではPython 3.10以降。GPUがあれば利用し、CPUでも実行可能。重みはbf16 safetensors。依存パッケージには個別のライセンスが適用されると記載されている。

対応言語: 音声合成の対応言語として、ヒンディー語、英語、ベンガル語、グジャラート語、カンナダ語、マラヤーラム語、マラーティー語、オディア語、パンジャーブ語、タミル語、テルグ語をモデルカードが列挙。（出典: https://huggingface.co/Oomni/mithi-v1-flash）
日本語対応: 日本語はモデルカード記載の対応言語一覧に含まれず、日本語音声合成への対応は確認できない。（出典: https://huggingface.co/Oomni/mithi-v1-flash）

## 使い方

- モデルカード記載の手順：`pip install -U huggingface_hub`、`hf download Oomni/mithi-v1-flash --local-dir mithi-v1-flash`、`cd mithi-v1-flash`、`pip install -r requirements.txt`、`python -m spacy download en_core_web_sm` の順に実行する。続いて例として `python inference.py --lang hi --voice charvi --text "नमस्ते" --out hindi.wav` の形式で音声を出力する。Pythonからは `from mithi_tts import Mithi`、`tts = Mithi(".")`、`tts.synthesize(text, lang="hi", voice="satvik")` を使う例が掲載されている。

## 変更履歴

- 2026-12-15: 初回登録

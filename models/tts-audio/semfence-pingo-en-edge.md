---
name: "Pingo English edge"
genre: "tts-audio"
url: "https://huggingface.co/semfence/pingo-en-edge"
model: "semfence/pingo-en-edge"
license: "cc-by-nc-4.0"
downloads: 107
likes: 6
created: "2026-12-27"
updated: "2026-12-27"
flags: []
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2138045640185958791"]
fetched_at: "2026-12-31T10:09:25Z"
---

# Pingo English edge

## 出来ること

- 英語テキストを24 kHz・モノラル音声に変換する小型TTSモデル。女性・男性の2音声があり、Python、C、ESP32向けの利用方法が掲載されている。モデルカードは、重み149.7 KiB、合計203,014パラメータと説明している。速度や品質の数値は作者掲載の測定値で、独立した実測としては扱わない。

## 目的・背景

- 作者は、マイクロコントローラーなどのエッジ環境で動く小型の英語音声合成を目的として説明している。モデルカードによれば英語専用で、アメリカ英語の2音声。音声クローニングと感情制御には対応しない。

## 収録ファイル

- モデルカードのファイル一覧には、model.safetensorsとconfig.json、量子化済み重み、Cエンジン、Pythonパッケージ、ESP32向けエンジンとファームウェア、辞書作成ツール、学習・評価用スクリプトが記載されている。

## 実行条件

- Python版はLinux/macOSとCコンパイラが必要で、NumPyは任意。WindowsはWSL経由と記載。ESP32向け手順はESP-IDF 5.5を指定し、実測値はクラシックESP32についてのみ掲載。商用利用にはSemFenceの書面許可が必要とされ、重み・サンプルはCC BY-NC 4.0、コードはPolyForm Noncommercial 1.0.0、辞書はCC BY 4.0と記載されている。

対応言語: 英語のみ。アメリカ英語の発音として説明されている。（出典: https://huggingface.co/semfence/pingo-en-edge）
日本語対応: 日本語入力への対応はなく、モデルカードは英語のみと明記している。（出典: https://huggingface.co/semfence/pingo-en-edge）

## 使い方

- Pythonでは配布アーカイブをpipでインストールし、`python -m pingo_en "Hello." hello.wav` の形式で音声を書き出せる。Cではリポジトリを取得して `cd c && make` の後、`./say "Hello." out.wav 0` を実行する。ESP32向けにはESP-IDF 5.5を用意し、`cd esp32` から `./build.sh /dev/ttyUSB0 /tmp/pingo` を実行する手順が掲載されている。

## 変更履歴

- 2026-12-31: 初回登録

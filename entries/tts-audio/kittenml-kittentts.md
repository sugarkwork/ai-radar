---
name: "KittenTTS"
genre: "tts-audio"
url: "https://github.com/KittenML/KittenTTS"
repo: "KittenML/KittenTTS"
stars: 17313
forks: 1097
open_issues: 158
size_kb: 7896
language: "Python"
created: "2025-08-05"
updated: "2026-12-14"
archived: false
license: "Apache-2.0"
commits_30d: 20
commits_90d: 81
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/cutetoxicguy/status/2120637694594453645"]
fetched_at: "2026-12-20T19:34:35.832584+00:00"
---

# KittenTTS

## 出来ること

- テキストから音声を生成するTTSライブラリ。公式READMEはKittenTTS 2について、5〜30秒の音声による話者クローニング、115種類の内蔵音声、感情タグ・イベントタグ・強調表記による表現制御を説明している。GPUなしで動作するとも記載されている。

## 目的・背景

- KittenMLの音声モデル群をPythonから利用するためのライブラリ。READMEには1.7BパラメータのKittenTTS 2のほか、小型の多言語モデルと軽量ONNXモデルも掲載されている。

## 依存関係

- READMEのクイックスタートではPython 3.10以降と`pip install kittenml`を案内。モデルと音声デコーダー、Python依存関係用に約2 GBのディスク容量を挙げている。NVIDIA GPU利用時はドライバーに合うPyTorch CUDAビルドが必要とされる。

## 実行条件

- READMEの前提条件は、空き容量約8 GBのCUDA GPU、または約6 GBのRAMを持つCPU環境。WindowsでPyTorchがVisual C++ランタイム不足を報告する場合は、Microsoftのランタイム導入を案内している。

対応言語: READMEの多言語機能一覧では20言語を記載: 英語、アラビア語、中国語、フランス語、ドイツ語、ヒンディー語、イタリア語、ポルトガル語、ロシア語、スペイン語、日本語、韓国語、トルコ語、オランダ語、スウェーデン語、デンマーク語、フィンランド語、スワヒリ語、ギリシャ語、ヘブライ語。（出典: https://github.com/KittenML/KittenTTS）
日本語対応: READMEはKittenTTS 2の多言語対応言語に日本語を含める。（出典: https://github.com/KittenML/KittenTTS）

## 最短手順

- 1. Python 3.10以降の環境で`pip install kittenml`を実行する。2. `from kittenml import KittenTTS`で読み込み、`m = KittenTTS("KittenML/kitten-tts-2")`でモデルを初期化する。3. `audio = m.generate("Hello, world.", voice="Matthew", preset="expressive")`のように音声を生成する。4. `soundfile`を使う例では`sf.write("output.wav", audio, m.sample_rate)`で保存する。

## 変更履歴

- 2026-12-20: 初回登録

---
name: "NeuDecide"
genre: "tts-audio"
url: "https://huggingface.co/neuphonic/neudecide"
model: "neuphonic/neudecide"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の各200MBという説明は公式カードの43MBと一致しない。対象モデルは音声合成モデルではない。公式のRaspberry Pi 5測定は呼び出し206ms、ロード499msで、投稿の512MB RAM・15ドルという条件は確認できない。速度とメモリは作者側の測定で、独立検証は未実施。"
downloads: 640
likes: 92
created: "2026-10-06"
updated: "2026-10-09"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134552138856710647"]
fetched_at: "2026-12-21T07:06:24Z"
---

# NeuDecide

## 出来ること

- 音声とJSON Schema形式のツール定義から、ツール名と引数を生成する。文字起こしを経由せず、重み取得後はオフラインで実行できると公式カードは説明している。

## 目的・背景

- ロボット掃除機の部屋指定など、選択肢が限定された音声操作向け。作者の評価では自由形式の引数に弱く、雑音でも呼び出しを生成する場合がある。音声区間検出や明示的な無操作ツールの利用を推奨している。

## 収録ファイル

- 公式カードによるとONNXのaudio_encoder、tool_encoder、decoder_stepで構成され、それぞれ22.5MB、10.1MB、10.0MB。モデル全体は約43MB。

## 実行条件

- Python 3.10～3.13、ONNX Runtime。初回はHugging Faceから重みを取得し、以後はキャッシュを利用する。GPU不要とされる。音声は最大30秒、ツール定義は1536トークン、出力は128トークンまで。Apache 2.0。

対応言語: 音声入力は英語のみ。（出典: https://huggingface.co/neuphonic/neudecide）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順は `pip install neudecide`。Pythonで `from neudecide import NeuDecide` とし、`NeuDecide.from_pretrained()` で読み込む。name、description、parametersを含むツール定義リストを作り、`model.generate("command.wav", tools)` で呼び出し候補を取得する。PCM WAVまたはNumPy配列を入力できる。

## 変更履歴

- 2026-12-22: 初回登録

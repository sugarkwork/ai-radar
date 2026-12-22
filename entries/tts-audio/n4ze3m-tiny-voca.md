---
name: "tiny-voca"
genre: "tts-audio"
url: "https://github.com/n4ze3m/tiny-voca"
repo: "n4ze3m/tiny-voca"
license: "Apache-2.0"
stars: 1053
language: "Python"
created: "2026-11-14"
updated: "2026-12-20"
forks: 124
open_issues: 2
commits_30d: 22
commit_cadence: "daily"
commits_90d: 68
size_kb: 264
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122193699304022187"]
fetched_at: "2026-12-21T14:48:54.285273+00:00"
---

# tiny-voca

## 出来ること

- 英語テキストから24 kHzの音声を生成する。固定音声F2・M2を選択でき、速度、ピッチ、ピッチ変動幅を調整できる。PyTorch、ONNX Runtime、ONNX Runtime Webに対応すると作者は説明している。音声クローンとストリーミングには非対応。固有名詞や特殊な綴りの読み間違いがある。

## 目的・背景

- 作者によると、約454万パラメータ、18 MBの小型音声合成モデル。CPU 4スレッドで実時間の約70倍の速度と報告している。コード、重み、学習レシピ、データセットを公開し、スクラッチから学習したとしている。速度は作者の報告値。

## 依存関係

- READMEのPython手順ではpip、リポジトリのown追加依存関係、Hugging Face CLI、モデル重みとphonemizerデータを使用する。Webデモの開発手順にはbashとnpx wranglerを使用する。

## 実行条件

- CPUまたはブラウザでの実行を想定。ONNX変換にはopset 16以上が必要。学習済み重みの学習にはRTX 4090 1枚で7.7時間かかったと作者は報告している。コミュニティ欄の日本語版は別プロジェクトであり、このリポジトリの標準モデルの対応範囲には含まれない。

対応言語: 音声合成出力は米国英語。標準モデルの対象は英語のみ。（出典: https://github.com/n4ze3m/tiny-voca）
日本語対応: 標準モデルは英語のみ。日本語モデルはCommunity欄に別プロジェクトとして掲載。（出典: https://github.com/n4ze3m/tiny-voca）

## 最短手順

- READMEのbash手順に従い、`git clone https://github.com/n4ze3m/tiny-voca.git`、`cd tiny-voca`、`pip install -e ".[own]"`、`hf download n4ze3m/tiny-voca --local-dir weights`、`export DIZIONE_DATA=weights/phonemizer` を実行する。続いて `python -m tiny_voca.infer --checkpoint weights/tiny-voca.pt --voice F2 --text "Hello! This is tiny voca." --output hello.wav` でWAVを出力する。

## 変更履歴

- 2026-12-22: 初回登録

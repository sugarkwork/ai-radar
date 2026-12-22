---
name: "Caramel-2"
genre: "tts-audio"
url: "https://github.com/naklecha/caramel-2"
flags: ["unverified"]
risk_notes: "速度・品質の数値は作者の測定結果。M3 Pro以外の性能は不明。Apple Silicon Mac以外はREADMEで未テストとされている。"
repo: "naklecha/caramel-2"
stars: 816
forks: 70
open_issues: 20
size_kb: 581
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134502804060545531"]
fetched_at: "2026-12-21T09:58:26.398363+00:00"
---

# Caramel-2

## 出来ること

- 1.1Bパラメータのテキスト音声合成モデル。英語の男女2音声、6種類のトーン、ためらい・言いよどみ・間の指定に対応するとREADMEは説明する。笑いと呼吸には専用タグがない。PythonからのストリーミングとWAV保存が可能。作者によるM3 Proでの測定では、ストリーミングの最初の音まで約0.2秒。間の指定は目安で、長文や数字・文字列では読み間違いが増える。

## 目的・背景

- 会話らしい音声を消費者向けハードウェアで生成するためのモデル。READMEではローカルでのオフライン実行と商用利用が可能と説明している。

## 依存関係

- READMEの手動導入手順ではgit、uv、ffmpegを使用する。Python 3.12の仮想環境を作り、requirements.txtから依存パッケージを導入する。モデルはHugging Faceから取得する。

## 実行条件

- Apple Silicon搭載Mac、約4 GBの空きディスクが必要と記載。モデルのダウンロードは約2.4 GB。作者のM3 Pro測定では最大5.3 GBのメモリを使用。ほかの環境への移植手順は提案段階。

対応言語: 音声合成は英語。（出典: https://github.com/naklecha/caramel-2）
日本語対応: READMEは音声合成を英語のみに限定しており、日本語音声合成は非対応。（出典: https://github.com/naklecha/caramel-2）

## 最短手順

- Apple Silicon Macでgit、uv、ffmpegを用意し、以下を実行する。
```bash
git clone https://github.com/naklecha/caramel-2.git
cd caramel-2
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/hf download naklecha/caramel-2 config.json tokenizer.json model.safetensors vocoder.safetensors voices.safetensors --local-dir weights
.venv/bin/python caramel.py --tone happy "I can't believe you remembered."
```
生成したWAVはgenerations/に保存される。男性音声は`--voice caramel-2-male`で指定できる。

## 変更履歴

- 2026-12-22: 初回登録

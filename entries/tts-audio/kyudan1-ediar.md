---
name: "eDIAR"
genre: "tts-audio"
url: "https://github.com/KyuDan1/eDIAR"
repo: "KyuDan1/eDIAR"
stars: 17
forks: 4
open_issues: 0
size_kb: 10200
language: "Python"
created: "2026-11-17"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 11
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122951194637165039"]
fetched_at: "2026-12-23T22:27:10.430259+00:00"
---

# eDIAR

## 出来ること

- 録音やライブ音声を話者ごとの時間区間に分割する。ストリーミングと非ストリーミングに対応し、複数録音間の話者の紐付けも作者が説明している。公開デモは事前計算済みの5会話の再生。ライブ推論は自身のGPU環境で実行する。

## 目的・背景

- 固定数の話者スロットを持つモデルに話者埋め込みのクラスタリングを組み合わせ、追加学習なしで話者数の制約を緩和する設計。ストリーミングでは90秒の窓を再クラスタリングし、ラベルは10秒間修正され得る。READMEの評価表はVoxConverse、AMI、ICSI、LibriSpeech-OpenSpkのDERを報告している。結果は作者報告であり独立実測は未実施。1.04秒と0.64秒は入力バッファ長で、計算・通信遅延を含まない。

## 依存関係

- Nemotron-3 Diarization、WeSpeaker ResNet34-LM、e-meansを使用。Python依存関係はrequirements.txt、ライブサーバー用はrequirements-live.txtに記載。モデルは初回利用時に取得され、必要に応じてHF_TOKENを設定する。コードはApache-2.0、同梱e-meansはMIT。モデルには個別ライセンスが適用される。

## 実行条件

- ライブデモにはCUDA GPUが必要。ブラウザのマイク利用にはlocalhostまたは信頼されたHTTPSが必要。公開再生デモにはGPUとPythonサーバーは不要。ライブサーバーは同時に1セッションを受け付け、音声はメモリ内に保持されるとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のファイル処理手順。
```bash
git clone https://github.com/KyuDan1/eDIAR.git
cd eDIAR
pip install -r requirements.txt
python examples/diarize.py meeting.wav
```
RTTMを標準出力する。非ストリーミングは `python examples/diarize.py meeting.wav --offline`。ライブ利用は追加で `pip install -r requirements-live.txt` を実行し、READMEのサーバー起動手順に従う。

## 変更履歴

- 2026-12-23: 初回登録

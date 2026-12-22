---
name: "CSM"
genre: "tts-audio"
url: "https://github.com/SesameAILabs/csm"
repo: "SesameAILabs/csm"
license: "Apache-2.0"
stars: 14764
forks: 1472
open_issues: 12
size_kb: 29
language: "Python"
created: "2025-02-26"
updated: "2025-05-27"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/replay_0x/status/2121579667412877816"]
fetched_at: "2026-12-21T08:22:01.538979+00:00"
---

# CSM

## 出来ること

- CSM-1Bはテキストと音声入力から音声を生成する。話者ごとの発話音声と文字起こしを文脈として渡せる。テキスト生成機能はなく、公開モデルは特定の声に追加学習されていない。

## 目的・背景

- Sesameが研究・教育向けに公開した音声生成モデル。Llamaを基盤とし、小型の音声デコーダーがMimiの音声コードを生成する。本人の明示的同意のないなりすましや欺瞞的用途は禁止されている。

## 依存関係

- requirements.txtの依存パッケージ、PyTorch、torchaudioを使用。Hugging FaceのLlama-3.2-1BとCSM-1Bへのアクセスが必要。一部の音声操作ではffmpegが必要になる場合がある。

## 実行条件

- READMEはCUDA対応GPUを要件とし、CUDA 12.4・12.6でテスト済みと説明する。Python 3.10推奨。Windowsではtriton-windowsを案内している。コード例にはMPS・CUDA・CPUの選択分岐があるが、CPUやMPSの動作保証は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSetupに従いリポジトリを取得し、Python 3.10の仮想環境で `pip install -r requirements.txt` を実行する。`NO_TORCH_COMPILE=1` を設定し、必要なモデルへのアクセスを取得して `huggingface-cli login` を行う。会話例は `python run_csm.py`。単文生成では `load_csm_1b(device=device)` で読み込み、`generator.generate(text="Hello from Sesame.", speaker=0, context=[], max_audio_length_ms=10_000)` の戻り値を `torchaudio.save` で保存する。

## 変更履歴

- 2026-12-22: 初回登録

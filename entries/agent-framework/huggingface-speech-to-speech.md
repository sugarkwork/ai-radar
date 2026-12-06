---
name: "Hugging Face Speech To Speech"
genre: "agent-framework"
url: "https://github.com/huggingface/speech-to-speech"
repo: "huggingface/speech-to-speech"
license: "Apache-2.0"
stars: 13971
language: "Python"
created: "2024-08-07"
updated: "2026-12-05"
forks: 1756
open_issues: 91
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9316
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるWhisper・ChatTTSバックエンドの選択肢と、クラウドLLM利用条件は、提供されたREADME本文では確認できない。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/ruyi3699/status/2120837510150443370"]
fetched_at: "2026-12-06T21:26:53.342031+00:00"
---

# Hugging Face Speech To Speech

## 出来ること

- READMEによると、VAD・音声認識・LLM・音声合成をつなぐ音声エージェントのパイプラインを提供し、各段階のバックエンドを交換できます。OpenAI RealtimeプロトコルをWebSocketとWebRTCで提供します。READMEは、既定の構成をSilero VAD、Parakeet TDT、Qwen3.5-4B、Qwen3-TTSと記載しています。

## 目的・背景

- オープンモデルを使い、ローカルで動作する音声エージェントを構築するためのプロジェクトです。READMEは、Reachy Miniロボットの会話バックエンドとして本番利用されていると説明しています。これはREADMEの記述であり、独立した実測ではありません。

## 依存関係

- 既定構成ではSilero VADとParakeet TDT、Qwen3.5-4B、Qwen3-TTSを利用します。LLM実行基盤はApple SiliconでMLX LM、それ以外ではTransformersとREADMEに記載されています。Linuxでは音声ライブラリとしてlibportaudio2とlibsndfile1の追加インストールが案内されています。

## 実行条件

- READMEはCPython 3.11〜3.14を案内し、3.11を推奨しています。Apple Silicon Macでは16 GBのユニファイドメモリ、NVIDIA搭載のLinux/Windowsでは24 GBのVRAMを目安として記載しています。CPUでの実行は遅い応答になるとされています。Windowsは互換性マトリクスの対象外で、Python 3.15も未対応です。Linuxの既定Qwen3-TTS用ホイールはCUDA 12.8とUbuntu 24.04を対象とします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順です。

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install speech-to-speech
speech-to-speech local
```

初回起動時にモデルをダウンロードします。Ubuntuでは事前に `sudo apt-get install libportaudio2 libsndfile1` を実行します。Windowsでは仮想環境を `.venv\\Scripts\\Activate.ps1` で有効化します。

## 変更履歴

- 2026-12-06: 初回登録

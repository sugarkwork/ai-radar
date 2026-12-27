---
name: "ComfyUI-Local-Narration-Japanese"
genre: "tts-audio"
url: "https://github.com/FURUYAN1234/ComfyUI-Local-Narration-Japanese"
repo: "FURUYAN1234/ComfyUI-Local-Narration-Japanese"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2026-09-14"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 14
size_kb: 2858
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/FURUYAN123456/status/2132267674663281104"]
fetched_at: "2026-12-27T00:31:55.080994+00:00"
---

# ComfyUI-Local-Narration-Japanese

## 出来ること

- READMEでは、Irodori、Qwen3-TTS、Gemini 3.8 Flash TTS、Flash-Lite TTS、ElevenLabsを切り替えるComfyUIワークフローとして紹介されています。AI相談・手動での台詞や声の設定、生成前の読み確認、音声生成、結果音声の再生・保存に対応すると説明されています。

## 目的・背景

- ComfyUI上で日本語ナレーションを作るためのワークフローとカスタムノードを配布しています。AIによる相談と手動設定を選べ、読みを確認してから生成する流れをREADMEで案内しています。

## 依存関係

- README記載の対応環境は、LinuxまたはWSL2上のUbuntu、Python 3.10〜3.12、NVIDIA CUDA GPU、導入済みComfyUIです。Git、FFmpeg、SoX、venv supportも必要とされています。AI相談にはLM Studio、lms CLI、qwen/qwen3.5-9bモデルが必要で、手動モードではLM Studioを使わないと記載されています。

## 実行条件

- READMEは検証構成として16 GB VRAMを記載していますが、必要最小量の保証ではないとしています。Gemini生成ではGemini APIキーとクラウドAPIを使い、料金が発生する場合があります。IrodoriまたはQwenをローカルで使う場合、APIキー登録は任意と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリZIPを取得して展開し、READMEの導入手順に従います。LinuxまたはWSL2のUbuntuにGit、FFmpeg、SoX、Python venv supportを用意し、ComfyUI環境と必要なモデルを別途準備します。AI相談を使う場合はLM Studio、lms CLI、qwen/qwen3.5-9bモデルも準備します。

## 変更履歴

- 2026-12-27: 初回登録

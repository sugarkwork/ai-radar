---
name: "Ultravox"
genre: "tts-audio"
url: "https://github.com/fixie-ai/ultravox"
flags: ["unverified"]
risk_notes: "README時点の出力はテキスト。音声トークン出力は将来構想として記載されている。日本語対応とWindowsでの実行条件は添付READMEでは不明。"
repo: "fixie-ai/ultravox"
stars: 4593
forks: 385
open_issues: 64
size_kb: 2557
language: "Python"
created: "2024-05-29"
updated: "2025-12-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/replay_0x/status/2121579667412877816"]
fetched_at: "2026-12-21T08:21:59.263728+00:00"
---

# Ultravox

## 出来ること

- 音声とテキストを扱い、音声入力に対してテキストを逐次出力する。READMEではLlama 3.3 70Bベースの標準モデルと8B版を紹介している。

## 目的・背景

- 音声をLLMの表現空間へ直接投影し、独立した音声認識段階を省く設計。著者は音声認識とLLMを分離した構成より応答が速いと説明している。比較実測値は添付READMEにない。

## 依存関係

- Mac向け手順ではHomebrew、Just、pyenv、Python 3.11、Poetryを使用する。音声拡張用のシステムパッケージは任意。

## 実行条件

- 学習時はLLMと音声エンコーダーを固定し、アダプターを学習する構成。著者はv0.4の学習にH100 GPU 8基を使用したと報告している。最小GPU要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのMac手順でJustとPython 3.11を準備し、リポジトリ内で `just install` を実行する。評価には `just eval --config_path ultravox/evaluation/configs/eval_config.yaml` を使用する。

## 変更履歴

- 2026-12-22: 初回登録

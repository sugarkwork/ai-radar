---
name: "SGLang-Omni"
genre: "model-serving"
url: "https://github.com/sgl-project/sglang-omni"
flags: ["unverified"]
risk_notes: "投稿文の画像・動画生成対応、およびIntel Arc（XPU）・Apple Silicon（MPS）対応は、提供された公式README本文では確認できないため未確認。H100のスループット向上値はREADMEがブログの報告として掲載しており、独立実測ではない。"
repo: "sgl-project/sglang-omni"
stars: 2445
forks: 1016
open_issues: 1601
size_kb: 427761
language: "Python"
created: "2026-01-07"
updated: "2026-12-25"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/xxxdemo9/status/2136384240593903666"]
fetched_at: "2026-12-25T11:00:32.927796+00:00"
---

# SGLang-Omni

## 出来ること

- マルチモーダル対話、音声生成・文字起こし、ストリーミング音声、バッチ音声などをOpenAI互換APIで提供する推論ランタイム。READMEはQwen3-Omni、MiniCPM-o 4.5などの対話・音声モデル、ネイティブ全二重会話、ASR→LLM→TTSのカスケード構成を案内している。

## 目的・背景

- 異なる計算特性・依存関係・リソース要件を持つ生成処理を、前処理、エンコーダ、自回帰エンジン、デコーダ、ボコーダなどの協調する段階として実行するためのランタイム。

## 依存関係

- 自回帰スケジューリングとモデル実行にSGLangを組み合わせる設計。段階間転送には共有メモリ、NCCL、NIXL、Mooncakeのバックエンドを記載。

## 実行条件

- READMEはv0.3.0のPyPI配布とインストール例を案内している。提供されたREADME本文から、対応GPU・OSの全条件や各モデル固有の実行要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のv0.3.0インストール例：`uv pip install --prerelease=allow "sglang-omni==0.3.0"`。モデルごとの起動・API利用手順はREADME内のCookbookおよびInstallationへのリンクを参照。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "SenseNova-Decision"
genre: "agent-framework"
url: "https://github.com/OpenSenseNova/SenseNova-Decision"
repo: "OpenSenseNova/SenseNova-Decision"
license: "Apache-2.0"
stars: 95
language: "Python"
created: "2026-12-21"
updated: "2026-12-26"
forks: 12
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 57836
archived: false
flags: ["unverified"]
risk_notes: "恐竜ゲームの画面から操作を選ぶ実験は、添付READMEでは確認できない。元投稿の紹介として記載し、公式READMEで確認した機能とは区別する。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136299081752629491"]
fetched_at: "2026-12-26T22:38:27.347615+00:00"
---

# SenseNova-Decision

## 出来ること

- 公式READMEによると、SenseNova Decisionはテキスト・画像・動画入力に対応する4Bパラメータのマルチモーダル意思決定モデルで、構造化予測、空間的グラウンディング、時間的グラウンディングを統合する。元投稿では、GGUF版を使ってChromeの恐竜ゲーム画面から操作を選ぶ一時停止式の試作が紹介されているが、この利用例はREADMEでは確認できない。

## 目的・背景

- 構造化予測と、画像・動画内の位置や時間区間に関する判断を扱う軽量モデルとしてREADMEで説明されている。ゲーム操作を直接選ばせる使い方は元投稿で紹介された実験であり、リアルタイム動作の実証ではないとされている。

## 依存関係

- Python版はGit、uv、Python 3.12を使うREADME掲載の手順がある。モデル重みはSafetensors形式で約9.1 GB。GGUFのC++実行にはビルドツールが必要で、動画入力にはFFmpegが必要とREADMEに記載されている。

## 実行条件

- READMEでは、Safetensors版はCUDA、Apple silicon（MPS）、またはCPUで実行可能とされる。GGUF版はLinuxまたはWindows上のNVIDIA CUDA、またはApple silicon上のMetalに対応すると記載。Windows x64用の実行手順も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython手順は、公式リポジトリをcloneし、`uv sync --locked --python 3.12`で環境を用意して有効化した後、`hf download`でモデルファイルと`native/*`を取得し、`python inference.py --model_path ./models/SenseNova-Decision-4B --input examples/en/email.json`を実行する流れ。画像・動画入力例、GGUF用のビルドと実行手順もREADMEから参照できる。

## 変更履歴

- 2026-12-26: 初回登録

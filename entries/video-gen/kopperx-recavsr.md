---
name: "ReCaVSR"
genre: "video-gen"
url: "https://github.com/kopperx/ReCaVSR"
repo: "kopperx/ReCaVSR"
license: "Apache-2.0"
stars: 46
language: "Python"
created: "2026-09-13"
updated: "2026-11-25"
forks: 3
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 18
size_kb: 68377
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるComfyUI統合、INT8 ConvRot版の容量・速度、21フレーム開始後に8フレームずつ処理する設定は、提示された公式READMEでは確認できません。README記載の標準手順と区別してください。モデル重み・デモ映像のライセンスは個別条件です。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/cutetoxicguy/status/2120509348342309205"]
fetched_at: "2026-12-18T06:17:08.865118+00:00"
---

# ReCaVSR

## 出来ること

- 公式READMEによると、ReCaVSRはWan2.2を基盤とするワンステップのストリーミング動画超解像方式で、過去ブロックの生成済み高解像度潜在表現を再利用し、低解像度入力で条件付けしたFlashDecoderで復号します。READMEは4倍出力例を掲載し、推論時に倍率を2倍または1.5倍へ変更できると記載しています。投稿が述べるComfyUI統合、INT8 ConvRotチェックポイント、8フレーム単位の設定はREADMEで確認できません。

## 目的・背景

- 長い動画の超解像をブロック単位の推論で行い、過去ブロックの潜在表現と層ごとの履歴範囲を使う設計です。READMEは推論がストリーミング方式である一方、現行の読み込み・書き込み処理はクリップ全体をCPUメモリにバッファすると説明しています。

## 依存関係

- README記載の導入方法はuvでロック済み依存関係をインストールします。実行にはHugging Faceから取得するチェックポイントが必要です。

## 実行条件

- Linux x86-64、Python 3.11〜3.13、NVIDIA GPU、CUDA 13.0互換ドライバー、uvが必要です。推論プロセスごとにGPUを1台使用します。出力はMP4とJSON実行レポートで、音声は含まれません。既存の出力ファイルは上書きしません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/kopperx/ReCaVSR.git`、`cd ReCaVSR`、`uv sync --locked`で取得・依存関係を導入します。`uvx hf download kopper/ReCaVSR transformer.safetensors prompt.safetensors flashdecoder.safetensors --local-dir checkpoints`で標準モデル重みを取得し、`uv run python inference.py --input assets/demo/input.mp4 --output outputs/demo_preview_x4.mp4 --scale 4 --frames 31`で31フレームのプレビューを実行します。初回はコンパイルのため時間がかかる場合があります。

## 変更履歴

- 2026-12-18: 初回登録

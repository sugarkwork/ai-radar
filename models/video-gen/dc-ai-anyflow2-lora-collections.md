---
name: "AnyFlow 2.0 LoRA Collections"
genre: "video-gen"
url: "https://huggingface.co/dc-ai/AnyFlow2-LoRA-Collections"
model: "dc-ai/AnyFlow2-LoRA-Collections"
license: "apache-2.0"
downloads: 0
likes: 38
created: "2026-12-04"
updated: "2026-12-08"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2130442918792142952"]
fetched_at: "2026-12-28T23:18:30+00:00"
---

# AnyFlow 2.0 LoRA Collections

## 出来ること

- 配布ページには画像生成用のFLUX.1 Dev・FLUX.3 Klein Base、動画生成用のWan2.1 T2V 14B、動画と音声の生成用のH3 T2VA 33B、参照素材から動画と音声を生成するH3 Ref2VA 33BのBF16 EMA LoRAが掲載されています。提供された推論設定は4ステップです。

## 目的・背景

- AnyFlow 2.0の公式資料は、生成途中の学生軌道を連続的にパラメーター化し、その同じ中間状態に軌道回帰と分布マッチングを適用するDTRを説明しています。資料は分布差を縮めることで純粋な速度回帰より安定した生成を得ると報告しています。これは著者側の説明と実験報告です。

## 収録ファイル

- FLUX.1 Dev、FLUX.3 Klein Base、Wan2.1 T2V 14B、H3 T2VA 33B、H3 Ref2VA 33Bの各アダプターと推論設定を収録。配布ページはLoRAアダプターをApache License 2.0としており、ベースモデルは別配布で各モデルの利用条件が適用されます。

## 実行条件

- 公式READMEはCondaのPython 3.11環境、CUDA 12.8向けPyTorch、requirements.txtの導入を案内しています。デモはtaskを指定して実行し、設定一式の推論例ではtorchrunを使用します。READMEは--nproc_per_nodeを利用可能なGPU数に合わせるよう案内しています。対応するベースモデルの別途取得が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- AnyFlow公式リポジトリのAnyFlow2.0ディレクトリで環境と依存関係を用意し、配布ページの手順でLoRA一式または対象フォルダーを取得します。使うタスクに対応したベースモデルも用意し、READMEのdemo.pyタスク指定または配布設定のtorchrunコマンドで実行します。

## 変更履歴

- 2026-12-28: 初回登録

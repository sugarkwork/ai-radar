---
name: "NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16"
genre: "model-serving"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16"
license: "other"
model: "nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16"
downloads: 2
likes: 41
created: "2026-12-20"
updated: "2026-12-22"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/TiagerBao/status/2135595626389967042"]
fetched_at: "2026-12-23T09:21:35Z"
---

# NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16

## 出来ること

- 4Bのテキスト生成モデル。共有層を推論時に1〜4回反復し、計算量を調整できる。最大256Kトークンのコンテキストを公称する。NVIDIAの評価では1回から4回でAIME25が74.8から94.6、SWE-bench Verifiedが47.1から65.5に上昇した。各設定は単一実行であり、独立実測ではない。

## 目的・背景

- 同じ重みを繰り返し使い、リクエストごとに推論計算量を調整する。NVIDIAによると2回反復では13ベンチマーク中10件で成功タスク当たりのコストが1回反復より低かった。最終ループのみのKVキャッシュは注意機構のキャッシュを1回反復相当に抑える設定であり、モデル全体のVRAM使用量を固定するものではない。

## 収録ファイル

- 対象はHugging FaceのBF16チェックポイント。NVFP4とGGUFは別の配布先。

## 実行条件

- NVIDIA GPU向け。公式カードはvLLMまたはllama.cppによる提供を案内する。反復機能を使うvLLM手順では専用ブランチを指定している。公開済み通常版の対応状況は導入時に確認する。長いコンテキストには追加のメモリが必要。

対応言語: モデルカードの対応言語欄は英語を指定。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードのvLLM節に従い、dory2-rebase-20261103ブランチを指定してインストールする。vllm serve nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 を起動し、--dtype bfloat16 と --hf-overrides '{"n_recurrent_loops": 2}' を設定する。公式手順では2回を初期設定として推奨する。メモリに応じて --max-model-len を調整する。詳細な依存バージョンと自投機デコード設定は公式カードのQuick Start Guideを参照。

## 変更履歴

- 2026-12-23: 初回登録

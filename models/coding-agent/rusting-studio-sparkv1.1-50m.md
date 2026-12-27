---
name: "SparkV1.1-50M"
genre: "coding-agent"
url: "https://huggingface.co/rusting-studio/SparkV1.1-50M"
model: "rusting-studio/SparkV1.1-50M"
license: "apache-2.0"
downloads: 570
likes: 3
created: "2026-12-23"
updated: "2026-12-26"
flags: ["unverified"]
risk_notes: "作者の学習レシピは元データ、教師応答、optimizer state、実験チェックポイントを含まず、別データ・ハードウェア・スケジュールで同じ結果になる保証はない。公開重みの独立評価や実機動作はここでは確認していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2137177687420530924"]
fetched_at: "2026-12-27T17:50:05Z"
---

# SparkV1.1-50M

## 出来ること

- 作者の説明では、英語の短い会話向けテキスト生成モデル。モデルカードにGGUF形式の公開重みがあり、RustingStrataでチャット推論する手順が案内されている。

## 目的・背景

- RustingStudioの小型言語モデル実験。作者は、学習コードとレシピを公開し、読者が自分のデータで構成や学習工程を追えるようにしている。

## 収録ファイル

- Hugging Faceの対象ページに公開重み。公式SparkTrainingリポジトリの対象モデルディレクトリにはarchitecture.rs、tokenizer.json、pretrain.sh、sft.shなどの学習関連ファイルがある。学習コード側のチェックポイント形式と配布GGUFは別用途で、READMEは公開GGUFを推論用と説明している。

## 実行条件

- 公式学習リポジトリはLinux、最近のstable Rust、Bash、Cコンパイラを記載。SparkV1.1のビルドにはPython 3、GNU sed、patchが必要。CPUでの学習・推論手順があり、CUDA利用にはCUDA Toolkit、NVCC、NVRTC、cuBLAS、対応ホストコンパイラが必要。公式RustingStrata資料ではSparkV1.1 50M ChatはCPUまたはCUDAで実行でき、既定contextは2,048 tokens、より長いcontextはexperimentalとされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 学習コードを使う場合は公式リポジトリのルートから対象レシピをビルドし、用意したUTF-8文書を1行1文書で分割・重複除去してtokenizeする。pretrain.shの各段階を順番に実行し、その後sft.shのfirst、final段階を実行する。配布GGUFの推論はモデルカードにあるRustingStrataのコマンドを参照。元データ等は同梱されず、独自データで作者の結果を再現できるかは未確認。

## 変更履歴

- 2026-12-27: 初回登録

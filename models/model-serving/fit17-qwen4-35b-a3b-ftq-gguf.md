---
name: "Qwen4-35B-A3B-FTQ-GGUF"
genre: "model-serving"
url: "https://huggingface.co/FIT17/Qwen4-35B-A3B-FTQ-GGUF"
model: "FIT17/Qwen4-35B-A3B-FTQ-GGUF"
license: "apache-2.0"
downloads: 4074
likes: 5
created: "2026-12-15"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "モデルカード掲載の比較評価は配布者による測定報告で、独立した再現確認は未確認。投稿の「GGUFを全方位で上回る」という一般化は、カードの比較対象・指標・評価条件を超えるため採用説明では断定しない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/FeitengLi/status/2133220479670374670"]
fetched_at: "2026-12-25T19:41:34Z"
---

# Qwen4-35B-A3B-FTQ-GGUF

## 出来ること

- Qwen4-35B-A3BをFTQ形式で量子化したGGUFモデルをローカル推論に利用できる。モデルカードはテキストチャットと画像入力に対応する構成を案内し、MTPによる投機的デコーディングの起動オプションも記載している。

## 目的・背景

- 配布者は、モデルをローカル環境で使える量子化リリースとして公開している。カードによると、基礎モデルにUkisAIのSwift-Qwen4-35B-A3Bを採用している。

## 収録ファイル

- メインテキストモデル（MTP込み、10.01 GiB）、n-gramテーブル（FTQ8_0_ROW、FTQ4_5_ROW、IQ4_NL）、画像入力用ビジョンエンコーダ（BF16、FTQ8_0）が案内されている。各ファイルの用途と容量はモデルカードを参照。

## 実行条件

- モデルカードの起動手順は、lifeiteng/llama.cpp の ftq ブランチから llama-server をビルドし、実行ファイルをPATHに通す構成。カードはCPU・GPUの最低メモリ要件や全対応OSを明示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルファイルのあるディレクトリで、モデルを `-m`、使用するn-gramテーブルを `--ple` に指定して `llama-server` を起動する。画像入力には `--mmproj` でビジョンエンコーダを指定し、MTPを有効にする場合は `--spec-type draft-mtp --spec-draft-n-max 1` を追加する。具体例はモデルカード参照。

## 変更履歴

- 2026-12-25: 初回登録

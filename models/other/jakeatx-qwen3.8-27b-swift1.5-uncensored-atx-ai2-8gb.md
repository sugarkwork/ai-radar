---
name: "Swift 1.5 Qwen3.8-27B Uncensored ATX AI2 8GB"
genre: "other"
url: "https://huggingface.co/jakeatx/qwen3.8-27b-Swift1.5-Uncensored-ATX-AI2-8GB"
model: "jakeatx/qwen3.8-27b-Swift1.5-Uncensored-ATX-AI2-8GB"
license: "other"
downloads: 3500
likes: 5
created: "2026-11-19"
updated: "2026-11-19"
flags: ["unverified"]
risk_notes: "カード記載時点で8GB向けllamAmpere v0.7.1は未公開予定とされている。8GB構成を現行環境で実行できるかは未確認。カードは10GB構成ならv0.7.0.1でも動作するとしている。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2123961098273542146"]
fetched_at: "2026-12-26T08:07:58.837428+00:00"
---

# Swift 1.5 Qwen3.8-27B Uncensored ATX AI2 8GB

## 出来ること

- Swift 1.5をベースにしたQwen3.8-27Bの量子化GGUFテキスト生成モデル。モデルカードにはMTP（multi-token prediction）対応と、8GBのRTX 30シリーズGPUで最大204,800トークンのコンテキストを使う構成が記載されている。カードのLiveCodeBench v6評価では作者が300試行中244件正解と報告している。

## 目的・背景

- 作者は、27Bモデルを8GB級GPUで長いコンテキストとMTPを使って実行するためのビルドとして説明している。Qwen3.8-27Bを基にしたUkisAIのSwift 1.5派生モデルを量子化したもの。カード記載の品質比較はSwift 1.5 BF16との出力分布の差などを測った作者の評価であり、一般的なタスク性能の独立検証ではない。

## 収録ファイル

- モデルカード記載の3ファイルを同じフォルダーに置く。GGUF本体 `qwen3.8-27b-Swift1.5-Uncensored-ATX-AI2-8GB.gguf`（8.39 GB）、疎注意マップ `lsa-qwen38-27b-d2048.gguf`、MTPドラフト層 `mtp-dm.gguf`。カードには各ファイルのSHA-256も掲載されている。

## 実行条件

- カード記載ではLinuxまたはWindows、NVIDIA RTX 30シリーズが対象。8GB構成はllamAmpere v0.7.1と`--preset 8dense`が必要とされるが、同版はカード上で未公開予定。10GB構成はv0.7.0.1と`--preset 10dense`でも実行可能と記載。stock llama.cppでは読み込めないと作者が説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カードの手順は、Hugging Face CLIでモデルリポジトリをローカルディレクトリへ取得し、`llama-server -m <GGUF本体のパス> --preset 8dense --host 127.0.0.1 --port 8080 --jinja --reasoning-format deepseek`で8GB構成を起動するもの。10GB構成は`--preset 10dense`を使う。推奨サンプリング設定としてtemperature 1.0、top-k 20、top-p 0.95、min-p 0を記載。

## 変更履歴

- 2026-12-26: 初回登録

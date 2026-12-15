---
name: "Boole-32B-A2.5B-Preview-GGUF"
genre: "model-serving"
url: "https://huggingface.co/precision-numerics/Boole-32B-A2.5B-Preview-GGUF"
model: "precision-numerics/Boole-32B-A2.5B-Preview-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "RTX 5090での評価・速度は配布者Precision Numericsの報告で、独立した再測定ではありません。実機での動作および実用性・再現性は未確認です。公式カードは専用フォークとboole-demoを使うCUDA GPU環境を必要条件とし、stock llama.cppでは未対応と記載。一方、カード上部の自動生成利用案内は標準llama.cppやvLLMなども提示しており、モデル固有のQuick Startとの適用範囲が一致しないため、記載した導入手順は専用フォークを使うQuick Startに限定しています。必要VRAMは明記されていません。"
downloads: 2188
likes: 15
created: "2026-11-10"
updated: "2026-11-20"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121424382773903720"]
fetched_at: "2026-12-15T07:00:35Z"
---

# Boole-32B-A2.5B-Preview-GGUF

## 出来ること

- Flintを基にしたテキスト生成用MoEモデル。モデルカードによると総パラメータ数32B、トークンあたりの有効パラメータ数2.5B。GGUFは9.0 GBで、ルーティングされた専門家の一部を削減し、残りを平均1.8 bit/weightで量子化したと配布者が説明しています。

## 目的・背景

- 作者Precision NumericsはFlintを小容量化したプレビュー版として公開し、ベンチマークとRTX 5090での推論速度を報告しています。評価値や速度は作者の測定報告であり、独立実測とは区別してください。

## 収録ファイル

- 対象リポジトリにはGGUFのQ2_0ファイル（モデルカード上のファイル表示は8.96 GB）が掲載されています。専用ランタイムは別のGitHubリポジトリ boole-demo が取得・ビルドする構成です。

## 実行条件

- モデルカードの専用Quick StartはCUDA GPUが必要と記載し、llama.cppの専用フォークを使用します。起動例ではモデルをGPUへ99レイヤー配置し、コンテキスト長32768を指定します。必要VRAMやCUDAの具体的な版はカードに記載がありません。対象カード上部の一般的な利用案内は別方式も掲げていますが、専用Quick Startの条件とは適用範囲が明確でないため、ここでは専用Quick Startを案内します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのQuick Startに従う場合：
```sh
git clone https://github.com/PrecisionNumerics/boole-demo.git
cd boole-demo
bash scripts/setup_llama_cpp.sh
hf download precision-numerics/Boole-32B-A2.5B-Preview-GGUF Boole-32B-A2.5B-Preview-Q2_0.gguf --local-dir model
GGML_CUDA_GRAPH_OPT=1 third_party/llama.cpp/build/bin/llama-server -m model/Boole-32B-A2.5B-Preview-Q2_0.gguf -ngl 99 -fa on -ub 1024 -c 32768
```
手順はモデルカードの記載を転記したもので、実行確認はしていません。

## 変更履歴

- 2026-12-15: 初回登録

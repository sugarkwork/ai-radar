---
name: "Surogate 3.7 35B-A3B NVFP4"
genre: "coding-agent"
url: "https://huggingface.co/surogate/Surogate3.7-35B-A3B-NVFP4"
model: "surogate/Surogate3.7-35B-A3B-NVFP4"
license: "apache-2.0"
downloads: 363
likes: 8
created: "2026-10-07"
updated: "2026-12-04"
flags: []
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2126005564069367821"]
fetched_at: "2026-12-31T23:49:23Z"
---

# Surogate 3.7 35B-A3B NVFP4

## 出来ること

- ツール接続を前提に追加学習された35B規模のMoEモデル。公式モデルカードは、約3Bパラメータをトークンごとに活性化し、タスク分解、ツール利用、複数段階の実行を行うエージェント用途を掲げています。ネイティブコンテキスト長は262,144トークンで、DGX SparkではYaRN factor 4により1,048,576トークンまで拡張する実行例があります。

## 目的・背景

- ローカルGPU環境で、ツール利用や長いコンテキストを扱うエージェント／業務ワークフローを構築するためのモデルとして公開されています。公式カードのベンチマークと速度・遅延の値は開発元の提示値で、独立した比較検証を示すものではありません。Terminal-Bench 2.1は初回失敗タスクを一度再試行した場合76.4%、初回のみでは61.8%と記載されています。

## 収録ファイル

- このリポジトリはNVFP4エクスポートです。モデルカードはルーティング対象のexpertをNVFP4、attention・linear-attention・出力headのprojectionをFP8、vision towerをBF16と説明し、MTP headを含むとしています。BF16重みは別の公式モデルカードにあると案内されています。

## 実行条件

- モデルカードのSurogate Engine手順はLinux x86_64とCUDA 13（driver 580以降）、またはDGX Sparkを対象としています。NVFP4版はRTX 50シリーズ、RTX PRO 6000、DGX Spark向けとして記載されています。RTX 5090 32GBでは最大262,144トークンの設定例、DGX SparkではYaRNによる最大1,048,576トークンと最大8エージェントの設定例があります。BF16版は約67GBのGPUメモリが必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例ではSurogate Engineを導入し、`surogate serve surogate/Surogate3.7-35B-A3B-NVFP4`にコンテキスト長、KV cache、ツール選択などのオプションを指定してサーバーを起動します。DGX Sparkで1Mコンテキストを使う例は`--max-model-len 1048576`とYaRN factor 4を指定します。カードにはOpenAI互換APIを使うPython例も掲載されています。記載されたコマンドと測定値は公式資料上の情報であり、ここでは実機での再現を確認していません。

## 変更履歴

- 2027-01-01: 初回登録

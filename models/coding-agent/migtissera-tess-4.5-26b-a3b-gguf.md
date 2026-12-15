---
name: "Tess-4.5-26B-A3B-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/migtissera/Tess-4.5-26B-A3B-GGUF"
model: "migtissera/Tess-4.5-26B-A3B-GGUF"
license: "apache-2.0"
downloads: 17844
likes: 45
created: "2026-11-27"
updated: "2026-11-27"
flags: ["unverified"]
risk_notes: "SWE-Bench Pro v2 Hard 82.4%とLongBench v2 67.2%は、カードの注記ではGGUF自体の独立評価ではなく、マージ済みチェックポイントでの測定値です。ベンチマーク手法と個別の結果はリンク先のモデルカード参照とされており、この確認では詳細条件や独立再現を確認していません。性能値は作者・配布者の報告として扱ってください。実用上の性能と再現性は未確認です。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/migtissera/status/2126349424406503712"]
fetched_at: "2026-12-15T08:28:20.753696+00:00"
---

# Tess-4.5-26B-A3B-GGUF

## 出来ること

- 公式モデルカードは、本モデルをllama.cpp向けのNVFP4 GGUFとして掲載し、コーディングエージェント用途、画像入力用vision projector、推測デコード用DSpark draftを説明しています。ツール定義を与えたエージェントループで利用でき、ツールがなければテキストで応答すると記載されています。これらは配布者の説明です。

## 目的・背景

- 作者はThinking MachinesのInkling 2 MiniをベースにしたTess-4.5のファインチューニングとして公開しています。モデルカードはSWE-Bench Pro v2 Hard 82.4%（42/51）とLongBench v2 67.2%（338/503）を記載し、注記でこれらはマージ済みチェックポイントでの測定値と説明しています。ベースモデルとの比較や性能は作者・配布者の報告であり、独立実測としては扱いません。

## 収録ファイル

- モデル本体 `Tess-4.5-Inkling-2-Mini-NVFP4.gguf`（17.6 GB）、任意のvision projector `mmproj-Tess-4.5-Inkling-2-Mini-BF16.gguf`（642 MB）、任意のDSpark draft `dspark-Tess-4.5-Inkling-2-Mini-BF16.gguf`（749 MB）が記載されています。

## 実行条件

- モデルカードはApple Silicon搭載機でユニファイドメモリ32 GB以上、または24 GBのRTX 4090を対象環境として挙げています。llama.cpp向けNVFP4 GGUFで、コンテキスト窓は最大1,048,576トークン、割当量は `-c` で設定すると説明されています。24 GB GPUで256Kコンテキストを使う設定例ではvision projectorとDSpark draftを省き、KV cacheをq8_0にするなどの指定があります。実際の必要メモリや速度は構成依存で、この確認では実行していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの手順例：llama.cppサーバーを使う場合、モデル本体と必要に応じて補助ファイルを取得し、`llama-server -m Tess-4.5-Inkling-2-Mini-NVFP4.gguf -mm mmproj-Tess-4.5-Inkling-2-Mini-BF16.gguf --spec-type draft-dspark -md dspark-Tess-4.5-Inkling-2-Mini-BF16.gguf --spec-draft-n-max 7 -c 262144 -np 1 -fa on --jinja --reasoning-preserve --host 127.0.0.1 --port 8787` のように起動します。モデルカードは作業ディレクトリをシステムプロンプトに明示し、実際に使わせるツール定義を渡すよう案内しています。カードにはllama.cppのほか、vLLM、Ollama、Docker Model Runner等の起動例もあります。記載手順の実用・再現性は未確認です。

## 変更履歴

- 2026-12-15: 初回登録

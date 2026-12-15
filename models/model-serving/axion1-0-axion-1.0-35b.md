---
name: "Axion 1.0-35B — Reproduction"
genre: "model-serving"
url: "https://huggingface.co/Axion1-0/Axion-1.0-35B"
model: "Axion1-0/Axion-1.0-35B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "カード記載のベンチマーク値と機能説明は配布者・論文著者による報告であり、独立に再測定した結果ではない。8 GPUの例が示されているが、必要なGPUメモリなど実行環境の詳細は利用環境に依存する。"
downloads: 851
likes: 78
created: "2026-10-16"
updated: "2026-11-04"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2119702113357861034"]
fetched_at: "2026-12-15T08:43:22Z"
---

# Axion 1.0-35B — Reproduction

## 出来ること

- モデルカードは、科学的推論、情報探索、ツールを用いた問題解決向けのモデルと説明している。モデルカード記載のベンチマーク比較では、Axion 1.0-35Bの reproduction checkpoint の結果としてHLE 52.8、BMB 35.3、SEAL-0 60.4、HiPhO 45.9、FS Olympiad 85.0、FS Research 55.0（いずれも%）を掲載している。これはカード上の報告値であり、独立検証ではない。

## 目的・背景

- モデルカードによると、これは論文「Axion 1.0: Open Agent Foundation Models, Simplified」の学習レシピに従った reproduction checkpoint。MoE構成で総パラメータ約35B、アクティブ約3B、重み精度BF16。カードは約18KのSFT例と、推論・調査・相互作用の3段階の学習を説明している。

## 収録ファイル

- Hugging FaceのモデルカードはSafetensors形式とBF16を掲載している。

## 実行条件

- モデルカードのvLLM起動例は8 GPUを使用し、tensor parallel sizeを8、dtypeをbfloat16、最大コンテキスト長を131072に設定する。GPUメモリに合わせて並列数とコンテキスト容量を調整するよう案内している。具体的な必要VRAMや対応GPUの一覧はカード上で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例では、`vllm serve Axion1-0/Axion-1.0-35B --served-model-name axion-35b --host 127.0.0.1 --port 8000 --tensor-parallel-size 8 --dtype bfloat16 --max-model-len 131072 --reasoning-parser qwen3 --enable-auto-tool-choice --tool-call-parser qwen3_coder` でサーバーを起動し、`http://127.0.0.1:8000/v1/chat/completions` にOpenAI互換形式のリクエストを送る手順がある。ツール利用エージェントの評価には、ツール呼び出しを実行するハーネスが別途必要とカードに記載。

## 変更履歴

- 2026-12-15: 初回登録

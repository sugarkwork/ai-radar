---
name: "Flint（Unsloth GGUF）"
genre: "coding-agent"
url: "https://huggingface.co/unsloth/flint-GGUF"
model: "unsloth/flint-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "24GB RAMでの動作や投稿にあるMac 125 tokens/s・RTX Spark 150 tokens/sは投稿者側の主張で、この対象リポジトリでの独立した実機確認は未確認。公式ガイドの一部手順・性能記載はflint-v1.1-GGUFを対象としているため、ここでは対象リポジトリ自身に記載された手順と混同していない。"
downloads: 101880
likes: 369
created: "2026-10-20"
updated: "2026-10-21"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/UnslothAI/status/2113046042908541083"]
fetched_at: "2026-12-15T08:23:51Z"
---

# Flint（Unsloth GGUF）

## 出来ること

- 配布ページは、Flintをコードベースの調査、バグ修正、機能実装、テスト作成を想定するMoE言語モデルと説明している。テキスト入出力、reasoning、複数ターンのツール利用をサポートすると記載。これらはモデルカードの説明であり、この登録での独立動作確認ではない。

## 目的・背景

- Recursiveが開発した39.8Bパラメータ、トークン当たり約2.5B activeのモデル。対象リポジトリにはBF16等のモデルファイルと複数の量子化GGUFが掲載されている。

## 収録ファイル

- 配布ページのファイル一覧にはBF16、flint-Q8_0.gguf、UD-IQ1_M、UD-IQ2_XXS、UD-IQ3_XXS、UD-Q2_K_XL、UD-Q3_K_XL、UD-Q4_K_XL、UD-Q5_K_XL、UD-Q6_K_XLが掲載されている。表示サイズはUD-Q3_K_XLが18.5GB、UD-Q4_K_XLが25.1GB。

## 実行条件

- 配布ページはllama.cppでのmacOS/Linux向け導入、WindowsのWinGet導入、ソースビルド手順を記載。またvLLM、Ollama、Docker Model Runner等の例も掲載。必要メモリは量子化方式、コンテキスト長、実行環境に依存し、対象リポジトリの記載だけでは特定構成での実用条件を確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの場合、配布ページの例ではmacOS/Linuxで `curl -LsSf https://llama.app/install.sh | sh` を実行後、`llama serve -hf unsloth/flint-GGUF:UD-Q4_K_XL` でローカルサーバーを起動するか、`llama cli -hf unsloth/flint-GGUF:UD-Q4_K_XL` でCLI推論する。Windowsでは `winget install llama.cpp` の後、同じserveまたはcliコマンドを使う例が記載されている。

## 変更履歴

- 2026-12-15: 初回登録

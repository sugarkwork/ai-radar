---
name: "Unsloth EmbeddingGemma 2 GGUF"
genre: "rag"
url: "https://huggingface.co/unsloth/embeddinggemma-2-GGUF"
model: "unsloth/embeddinggemma-2-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の「0.5GB RAM」は対象モデルの条件として一次資料で確認できない。UnslothガイドはGGUFの例で176 MBのファイルサイズを示すが、実行時RAM要件は確認できない。本文のコマンドや性能は実機で再現確認していない。"
downloads: 76866
likes: 378
created: "2026-10-06"
updated: "2026-10-07"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/UnslothAI/status/2107505698531868941"]
fetched_at: "2026-12-15T08:25:37.931260+00:00"
---

# Unsloth EmbeddingGemma 2 GGUF

## 出来ること

- Google DeepMindのEmbeddingGemma 2をGGUF形式で利用できる。モデルカードはテキスト（コードを含む）、画像、動画、音声を768次元の共通ベクトル空間に埋め込むモデルと説明し、検索、RAG、分類、クラスタリングなどを用途例に挙げている。これらはモデルカードの説明であり、この登録での独立評価ではない。

## 目的・背景

- ローカル環境で埋め込みモデルを動かすための配布物。モデルカードはテキストモデル270Mパラメータに、任意で利用する画像170M・音声300Mのエンコーダを組み合わせた合計740Mパラメータの構成としている。

## 収録ファイル

- 対象リポジトリにはEmbeddingGemma 2のGGUF量子化ファイルが収録されている。Unslothガイドは例としてUD-Q4_K_XLの176 MBファイルをダウンロードする手順を掲載している。

## 実行条件

- 対象リポジトリのREADMEはllama.cppを使ったmacOS/Linux、Windows、ソースビルドの起動例とOllama等の利用例を掲載。UnslothガイドはGit、CMake、C++コンパイラを用いたllama.cppのビルド例を示し、EmbeddingGemma 2対応を含むビルドが必要と記載する。実行時メモリ要件は確認できない。

対応言語: モデルカードによると100以上の言語に対応。条件・個別言語の完全な一覧は確認できない。（出典: https://huggingface.co/unsloth/embeddinggemma-2-GGUF）
日本語対応: 日本語が100以上の対応言語に含まれるか、個別の明示はモデルカードで確認できない。（出典: https://huggingface.co/unsloth/embeddinggemma-2-GGUF）

## 使い方

- 対象リポジトリREADMEの例では、macOS/Linuxで `curl -LsSf https://llama.app/install.sh | sh`、Windowsでは `winget install llama.cpp` の後、`llama serve -hf unsloth/embeddinggemma-2-GGUF:UD-Q4_K_XL --embeddings` を実行する。Unslothのガイドにはllama.cppをビルドし、GGUFを取得してローカル埋め込みサーバーを起動し、OpenAI互換の `/v1/embeddings` APIへ問い合わせる詳細な手順もある。掲載手順は出典の説明で、実機での動作確認は未実施。

## 変更履歴

- 2026-12-15: 初回登録

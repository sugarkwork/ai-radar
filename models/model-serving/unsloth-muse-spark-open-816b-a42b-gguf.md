---
name: "Muse-Spark-Open-816B-A42B-GGUF"
genre: "model-serving"
url: "https://huggingface.co/unsloth/Muse-Spark-Open-816B-A42B-GGUF"
model: "unsloth/Muse-Spark-Open-816B-A42B-GGUF"
license: "other"
downloads: 11411
likes: 79
created: "2026-09-19"
updated: "2026-10-15"
flags: ["unverified"]
risk_notes: "作者ガイドは2-bit版が256GBのRAM/VRAM/ユニファイドメモリで動くと説明する一方、同ページの必要メモリ表では2-bitが250–316GBとしている。量子化形式・モデルファイルごとの実使用量や実行条件は一律には確定できない。投稿の「Mac Studioで動作」は投稿者の主張であり、この候補の独立した動作確認としては扱っていない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/UnslothAI/status/2110789209867112779"]
fetched_at: "2026-12-15T08:24:23.321575+00:00"
---

# Muse-Spark-Open-816B-A42B-GGUF

## 出来ること

- Unslothのモデルカードは、816B総パラメータ・約42BアクティブのMoEモデルで、テキスト・画像・動画・音声を入力しテキストを出力、最大1Mトークンのコンテキストに対応すると説明している。カードはローカルでのllama.cpp、Transformers、vLLM、SGLang等の利用手順を掲載している。

## 目的・背景

- UnslothはMuse Spark Open向けDynamic GGUF量子化のローカル実行ガイドを公開している。ガイドでは量子化により必要メモリを抑える方法と、推論設定の例を案内する。性能や量子化による品質保持に関する評価は作者側の説明であり、独立評価ではない。

## 収録ファイル

- モデルリポジトリには複数のDynamic GGUF量子化版と、画像・音声用のmmprojファイルがある。配布ページはUD-Q4_K_XLを使うllama.cppの実行例を示している。

## 実行条件

- Unslothガイドは総メモリ（RAM+VRAMまたはユニファイドメモリ）の目安として1-bit 180–212GB、2-bit 250–316GB、3-bit 346–410GB、4-bit 512GB、6-bit 640GB、8-bit 870–950GBを示し、長いコンテキストには追加メモリが必要としている。掲載の実行例はllama.cpp。個別Mac Studio構成での動作条件は確認していない。

対応言語: 不明。確認したモデル資料は入力可能な自然言語の網羅的な対応一覧を示していない。（出典: https://unsloth.ai/docs/models/muse-spark-open）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例（llama.cpp、macOS/Linux）：`curl -LsSf https://llama.app/install.sh | sh` で導入後、`llama serve -hf unsloth/Muse-Spark-Open-816B-A42B-GGUF:UD-Q4_K_XL` でサーバーを起動するか、`llama cli -hf unsloth/Muse-Spark-Open-816B-A42B-GGUF:UD-Q4_K_XL` でCLI推論する。作者ガイドではUnsloth DesktopのModel hubでMuse Spark Openを検索し、量子化版を選択してダウンロード・実行する手順も案内している。

## 変更履歴

- 2026-12-15: 初回登録

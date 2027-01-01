---
name: "LFM3-Omni-2B-GGUF"
genre: "tts-audio"
url: "https://huggingface.co/LiquidAI/LFM3-Omni-2B-GGUF"
model: "LiquidAI/LFM3-Omni-2B-GGUF"
license: "other"
downloads: 172403
likes: 253
created: "2026-10-27"
updated: "2026-11-03"
flags: ["unverified"]
risk_notes: "投稿にあるQ8_0重み2.36GB、8GB環境でのVRAM使用量約4.4～5.4GiBという数値は、確認した配布元ページでは裏付けられず、実機でも未検証。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2137671598106615890"]
fetched_at: "2027-01-01T17:49:06Z"
---

# LFM3-Omni-2B-GGUF

## 出来ること

- LiquidAIの公式ページでは、テキスト・画像・動画・音声を入力し、テキストまたは音声で回答するオンデバイス向けGGUFモデルと説明されている。音声認識、音声合成、画像理解、動画理解、動画の映像と音声を合わせた質問応答の使用例が掲載されている。音声からのツール呼び出し例もあるが、呼び出し後のツール実行は利用側アプリケーションで処理する手順。

## 目的・背景

- 単一モデルで複数の入力・出力モダリティを扱うLFM3-Omni-2Bの、CPU・GPUでのローカル推論向けGGUF版。公式モデルカードの仕様は2.17Bパラメータ、32Kトークンのコンテキスト長。公式の説明と例は提供者によるもので、ここでは独立した品質・速度・VRAMの実測を確認していない。

## 収録ファイル

- 配布ページにQ4_0、Q4_K_M、Q8_0、BF16、F16などの量子化・精度バリエーションが掲載されている。ページ上の表示容量はQ4_0 1.05GB、Q4_K_M 1.1GB、Q8_0 1.85GB、BF16/F16 3.47GB。llama.cppの`-hf`利用例では、モデルに加えてvisionおよびaudio projectorも取得すると説明されている。

## 実行条件

- 配布元はllama.cpp b11960（v0.8.0）以降を案内し、CPU・GPUでのローカル推論に対応すると記載。動画入力には`ffmpeg`がPATHに必要。llama.cppでは`--reasoning off`を指定する例がある。ほかにLlama.app、LM Studio、Ollama等の利用案内があるが、対応モダリティと必要バージョンはアプリごとに異なる。

対応言語: 公式モデルカード記載のテキスト言語: 英語、アラビア語、中国語、フランス語、ドイツ語、イタリア語、日本語、韓国語、ポルトガル語、スペイン語、ベトナム語、タイ語、インドネシア語、ヒンディー語、ロシア語、ポーランド語。音声言語・ロケール: アラビア語、デンマーク語、ドイツ語、ギリシャ語、英国英語、米国英語、フィンランド語、フランス語、ヘブライ語、イタリア語、日本語、韓国語、オランダ語、ポーランド語、ポルトガル語、スペイン語、スウェーデン語、トルコ語、中国語。（出典: https://huggingface.co/LiquidAI/LFM3-Omni-2B）
日本語対応: 公式モデルカードはテキスト対応言語と音声対応言語・ロケールの両方に日本語を列挙している。記載は対応言語の案内であり、日本語での性能を独立評価した結果ではない。（出典: https://huggingface.co/LiquidAI/LFM3-Omni-2B）

## 使い方

- llama.cppの公式配布ページ例では、`llama serve -hf LiquidAI/LFM3-Omni-2B-GGUF:Q4_K_M --reasoning off --temp 0 --port 8080`でサーバーを起動する。CLIの例は`llama cli -hf LiquidAI/LFM3-Omni-2B-GGUF:Q4_K_M`に入力ファイルや指示を加える形式。音声認識では`Perform ASR in <language>.`、動画理解では映像と音声を使う旨のシステム指示を指定する。音声合成では`llama-tts`にモデルとmmprojを渡す例がある。詳細な入力例と制約は配布元ページを参照。

## 変更履歴

- 2027-01-01: 初回登録

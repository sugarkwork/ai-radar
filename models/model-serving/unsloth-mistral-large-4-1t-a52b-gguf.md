---
name: "Unsloth Mistral Large 4 1T-A52B GGUF"
genre: "model-serving"
url: "https://huggingface.co/unsloth/Mistral-Large-4-1T-A52B-GGUF"
model: "unsloth/Mistral-Large-4-1T-A52B-GGUF"
license: "other"
downloads: 9746
likes: 57
created: "2026-10-29"
updated: "2026-10-29"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/UnslothAI/status/2115812784189620265"]
fetched_at: "2026-12-15T08:22:05Z"
---

# Unsloth Mistral Large 4 1T-A52B GGUF

## 出来ること

- Unslothの説明では、Mistral Large 4のGGUF量子化モデルをローカルで実行でき、llama.cppでローカルのOpenAI互換サーバーを起動したり、ターミナルから推論したりできます。Unslothは、最小のUD-IQ1_Sを約233 GB、UD-IQ1_Mを約260 GBと記載しています。

## 目的・背景

- 大規模なMistral Large 4を量子化して、必要なストレージとメモリを抑えながらローカル実行するための配布物です。UnslothはUD-IQ1_Sが元モデルのtop-1 agreement 90.6%、UD-IQ1_Mが92.3%と報告しています。これらはUnslothが示す評価値で、独立した実測結果ではありません。

## 収録ファイル

- Hugging Faceの配布ページでは複数のGGUF量子化版を提供し、vision projector（mmproj）とDSpark speculative decoding draftも含むと記載しています。配布ページの例にはUD-Q4_K_XLもあります。各量子化版のファイル一覧とサイズは配布ページで確認してください。

## 実行条件

- Unslothのガイドが示す総メモリ目安（RAM＋VRAM、またはユニファイドメモリ）は、1-bit 256–270 GB、2-bit 310–390 GB、3-bit 435–500 GB、4-bit 630 GB、8-bit 1.2 TBです。量子化ファイルのサイズに加え、OS、KV cache、runtime buffersの余裕が必要で、長いコンテキストではさらにメモリを使うと説明されています。Hugging FaceページにはmacOS/Linux/Windows向けのllama.cpp導入例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging Faceの配布ページにあるllama.cpp例（macOS/Linux）は、`curl -LsSf https://llama.app/install.sh | sh`で導入し、`llama serve -hf unsloth/Mistral-Large-4-1T-A52B-GGUF:UD-Q4_K_XL`でサーバーを起動するか、`llama cli -hf unsloth/Mistral-Large-4-1T-A52B-GGUF:UD-Q4_K_XL`でターミナル推論します。実行する量子化名は利用可能なファイルに合わせて選びます。Unslothガイドは別途、Unsloth Desktopでモデルを検索・取得する手順と、API実行例を掲載しています。

## 変更履歴

- 2026-12-15: 初回登録

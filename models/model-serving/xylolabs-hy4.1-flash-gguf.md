---
name: "Hy4.1-flash-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Xylolabs/Hy4.1-flash-GGUF"
model: "Xylolabs/Hy4.1-flash-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "投稿記載の必要メモリ（IQ2_M 59GB、Q4_K_M 100GB、Q8_0 168GBなど）は配布元カードのGGUFファイルサイズ（それぞれ91.9GB、133.5GB、201.5GB）と一致しない。投稿の必要メモリ値の算出条件はカード上で確認できず、実際の必要RAM・VRAM量としては未確認。カードも「-fitt 4096」でGPUあたり4GBを空け、残りをRAMに配置すると説明している。"
downloads: 80517
likes: 10
created: "2026-12-24"
updated: "2026-12-26"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2136625004964143518"]
fetched_at: "2026-12-26T09:33:54Z"
---

# Hy4.1-flash-GGUF

## 出来ること

- Tencent Hy4.1 flashをGGUF量子化形式で利用できる。配布元はテキストと画像の入力に対応すると説明している。量子化ごとの精度比較表も掲載されている。

## 目的・背景

- 配布者は、メモリ制約のある環境向けに複数の量子化ファイルを提供している。カード記載の比較では、IQ2_MはQ8_0よりBF16とのKL divergenceが大きく、同一トークン選択率も低い。これらは配布者が記載した比較結果で、独立検証ではない。

## 収録ファイル

- 複数のGGUF量子化ファイルを配布。カードのファイルサイズ表にはIQ2_M 91.9GB、IQ3_XXS 100.5GB、IQ3_S 107.9GB、Q3_K_M 114.2GB、IQ4_XS 122.6GB、Q4_K_M 133.5GB、Q8_0 201.5GBとある。画像利用にはmmprojファイルも配布一覧に含まれる。

## 実行条件

- カードの手順はllama.cpp b13681以降を指定。例ではCUDAを有効にしてビルドし、llama-serverを起動する。配布者の説明では、-fitt 4096は各GPUに4GBを残し、残りをシステムRAMに置く設定。Engramテーブルの一部はディスク上に置かれるためSSDを推奨している。必要メモリの実機検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppをb13681以降にし、カードの例に沿ってビルドする。起動例: `./build/bin/llama-server -hf Xylolabs/Hy4.1-flash-GGUF:Q4_K_M -c 32768 -fitt 4096 --jinja --port 8080`。別の量子化を使う場合はモデル指定のQ4_K_Mを置き換える。

## 変更履歴

- 2026-12-26: 初回登録

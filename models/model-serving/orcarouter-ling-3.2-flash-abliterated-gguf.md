---
name: "Ling-3.2-flash-abliterated-GGUF Mix-189G"
genre: "model-serving"
url: "https://huggingface.co/orcarouter/Ling-3.2-flash-abliterated-GGUF"
model: "orcarouter/Ling-3.2-flash-abliterated-GGUF"
license: "mit"
downloads: 6434
likes: 9
created: "2026-12-08"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "配布者の記載ではファイルは189.4 GBで、256 GB級の統合メモリまたはRAM＋VRAM環境を想定。実際の利用可能なメモリ量や速度は環境で異なり、Mac、CPUのみ、部分オフロード、Ollama、LM Studioでの動作は未確認とされる。モデルファイルへのアクセスにはHugging Faceへのログインと条件への同意が必要。安全性の拒否機能を弱めたモデルであり、モデルカードはガードレールが大幅に低下したと説明している。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/OrcaCyberHQ/status/2130730183900778514"]
fetched_at: "2026-12-28T09:20:00Z"
---

# Ling-3.2-flash-abliterated-GGUF Mix-189G

## 出来ること

- Ling-3.2-flashをabliterationし、混合精度で量子化したGGUFモデルをllama.cpp等からローカル実行できる。配布者はMix-189Gを単一ファイルのテキスト専用ビルドとして掲載。

## 目的・背景

- 配布者の説明では、拒否動作を弱めたLing-3.2-flashを、stock llama.cpp型を使う189.4 GBの混合精度GGUFに量子化したモデル。モデルカードは安全ガードレールが大幅に低下し、多くの有害な依頼に応答する場合があると警告し、正当な研究用途を掲げている。

## 収録ファイル

- モデルカードの一覧では `Ling-3.2-flash-abliterated-Mix-189G.gguf`（189.40 GB）と、ベースモデルから継承したMIT Licenseを記載。ビルドはテキスト専用で、vision towerとMTP layerは変換されていない。

## 実行条件

- モデルカード記載の確認環境はCUDA搭載8×H200、llama.cpp b13046。配布者は256 GB級の統合メモリまたはRAM＋VRAM環境向けとしており、ファイルサイズ以外にKV cacheと計算バッファ用の余裕が必要と説明。Apple Metal、CPUのみ、部分オフロード、Ollama、LM Studioでの動作は未確認。配布者の検証ではMix-189Gのnext-token一致率はabliterated BF16比91.2%で、長い推論や数学が先に劣化しやすいとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載のllama.cpp手順は、llama.cppを取得してb13046に切り替え、CUDA有効で `llama-server` と `llama-cli` をビルドし、Hugging Face CLIでMix-189Gファイルを取得して起動する流れ。例では `hf download orcarouter/Ling-3.2-flash-abliterated-GGUF --include "Ling-3.2-flash-abliterated-Mix-189G.gguf" --local-dir ./ling-gguf`、続いて `build/bin/llama-server -m ling-gguf/Ling-3.2-flash-abliterated-Mix-189G.gguf -c 32768 --parallel 8 -ngl 999 --jinja --port 8080 --temp 1.0 --top-p 0.95 --top-k 20`。配布者によればOpenAI形式の `/v1/chat/completions` を利用可能。ファイルへのアクセスにはHugging Faceでログインし、アクセス条件に同意する必要がある。

## 変更履歴

- 2026-12-28: 初回登録

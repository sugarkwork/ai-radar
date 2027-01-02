---
name: "GigaChat 4 37B-A4B GGUF"
genre: "coding-agent"
url: "https://huggingface.co/ai-sage/GigaChat4-37B-A4B-GGUF"
model: "ai-sage/GigaChat4-37B-A4B-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "生成速度はモデルカード記載のllama.cpp特定リビジョン・指定ハードウェアとベンチマーク条件での値。別環境での速度や再現性は未確認。利用条件はNoncommercial License 1.0で、商用利用は許諾範囲外。"
downloads: 82775
likes: 187
created: "2026-11-22"
updated: "2026-12-02"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2126483993822732584"]
fetched_at: "2027-01-02T01:17:17+00:00"
---

# GigaChat 4 37B-A4B GGUF

## 出来ること

- GigaChat 4 37B-A4Bのinstruction-tuned GGUF重みを配布。モデルカードはinstant/reasoningモードの切り替え、ツール呼び出し、構造化出力などを説明し、llama.cppでの起動例とツール呼び出しリクエスト例を掲載している。

## 目的・背景

- ローカル推論向けに複数のGGUF量子化版を提供し、llama.cppから利用する手順を案内している。モデルカードの速度表はMTP draft decodingの有効・無効を比較している。

## 収録ファイル

- モデルカード掲載の量子化版: Q4_K_M 23.3 GB、Q6_K 31.5 GB、Q8_0 40.7 GB、BF16 76.6 GB。

## 実行条件

- モデルカードの例はllama.cppのGigaChat4対応PRを取得して使用し、ベンチマークはcommit 0541e50e2f。GPU例はCUDAビルド、CPU例はCPUビルド。重み、KV cache、計算バッファ用のメモリが必要。カード記載の速度はGPUが8×NVIDIA H100 80 GB、CPUが2×AMD EPYC 9474F・64 threadsの条件。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのllama.cpp例では、ggml-org/llama.cppのPR 32767を取得し、Q4_K_MのGGUFをダウンロード後、llama-serverを起動する。MTPは`--spec-type draft-mtp --spec-draft-n-max 3`で指定し、無効化時は`--spec-type none`に置き換える。カードにはCPU/GPUのビルド例と、instant/reasoning切り替えおよびtool callを含むリクエスト例がある。

## 変更履歴

- 2027-01-02: 初回登録

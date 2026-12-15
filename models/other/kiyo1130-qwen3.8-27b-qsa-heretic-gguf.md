---
name: "Qwen3.8-27B-QSA-Heretic-GGUF"
genre: "other"
url: "https://huggingface.co/Kiyo1130/Qwen3.8-27B-QSA-Heretic-GGUF"
model: "Kiyo1130/Qwen3.8-27B-QSA-Heretic-GGUF"
license: "apache-2.0"
downloads: 5111
likes: 5
created: "2026-11-24"
updated: "2026-11-28"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/Naritaasah1/status/2126546506975257081"]
fetched_at: "2026-12-15T08:27:02Z"
---

# Qwen3.8-27B-QSA-Heretic-GGUF

## 出来ること

- Qwen3.8-27B-QSAをHereticで処理したモデルのGGUF量子化版。モデルカードの説明ではHereticは拒否挙動を対象としており、同じ入力でも親モデルと異なる応答を返すことがある。v2はTrial #100のBF16チェックポイントから独立に量子化した版で、Q6_K、Q4_K_M、IQ4_XS、NVFP4、Q3_K_Mが掲載されている。

## 目的・背景

- 配布者によると、v1はマージ済みbitsandbytes NF4出力を復元してGGUFへ再量子化したもの、v2はTrial #100のBF16チェックポイントを元にしたもの。元投稿は推論精度が以前より向上したと述べているが、これは投稿者の説明であり、独立した品質比較の結果としては確認できない。配布ページもv2の試験を品質・安全性ベンチマークとは位置づけていない。

## 収録ファイル

- v2の量子化形式と掲載サイズ：Q8_0 29.26 GB、Q6_K 22.64 GB、Q4_K_M 17.02 GB、IQ4_XS 15.63 GB、NVFP4 19.90 GB、Q3_K_M 13.71 GB。ページには別にv1のQ4_K_MとIQ4_XSも掲載されている。

## 実行条件

- 配布者の記載では、スパースQSA推論にはQSA対応版llama.cppを使用する。v2のスモークテストはRTX 5090上で行われ、MTPは無効。マルチモーダル入力と標準版llama.cppでの動作は未検証。NVFP4は互換性のあるQSA CUDAビルドを使用したとのこと。

対応言語: 英語、日本語、簡体字中国語（モデルカード掲載）（出典: https://huggingface.co/Kiyo1130/Qwen3.8-27B-QSA-Heretic-GGUF）
日本語対応: モデルカードは日本語を掲載しているが、個別タスクや性能水準の保証は確認できない。（出典: https://huggingface.co/Kiyo1130/Qwen3.8-27B-QSA-Heretic-GGUF）

## 使い方

- モデルカードはスパースQSA推論にQSA対応版llama.cppを使うよう案内している。具体的な起動コマンドは確認できなかった。

## 変更履歴

- 2026-12-15: 初回登録

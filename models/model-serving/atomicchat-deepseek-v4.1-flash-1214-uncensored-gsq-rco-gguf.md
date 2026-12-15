---
name: "DeepSeek V4.1 Flash 1214 Uncensored GSQ-RCO GGUF"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF"
model: "AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF"
license: "mit"
downloads: 20800
likes: 252
created: "2026-12-14"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "投稿の「12 GB GPUで実行可能」という主張は、対象の1214版について確認できない。配布者のガイドでは12 GB GPU向けを1017版とし、1214版のGGUFは約223〜304 GBと記載。対象リポジトリでは配布者がIQ2_XXS版の生成をA100 80 GB＋CPUオフロードで試したと報告し、他の5ビルドはこのリビジョンで生成テストなしとしている。これらは配布者の報告であり、独立した実機検証ではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/PixelAigc/status/2132617761222451696"]
fetched_at: "2026-12-15T15:32:20Z"
---

# DeepSeek V4.1 Flash 1214 Uncensored GSQ-RCO GGUF

## 出来ること

- DeepSeek V4.1 Flash 1214を基にした、編集済みGGUFモデルをローカル推論に使うための配布物。配布ページでは6種類のビルドを案内し、1ビルドにつき対応する7シャードを揃えて先頭シャードを開くよう説明している。

## 目的・背景

- 配布者の説明では、拒否動作を減らす編集をベースモデルの重みに適用し、GSQ-RCO形式で量子化したモデル。配布者は編集済みとする表現を使用しているが、拒否の減少などの効果は配布者側の主張として扱う。

## 収録ファイル

- 配布者が掲載する各ビルドの容量は約222.88〜303.70 GB。容量には任意のvision projectorとDSpark draft modelを含まない。7シャードを同じビルドから揃える必要があり、単体LoRAを重ねて読み込まないよう記載されている。

## 実行条件

- 配布者の例はHugging Face CLIでQ2_K-Fastの7シャードを取得し、llama.cppのllama-serverで先頭ファイルを指定する手順。対象モデルは大容量で、投稿にある12 GB GPUでの実行条件は確認できない。配布者の生成確認はIQ2_XXSの1ビルドをA100 80 GBとCPUオフロードで行ったとの報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者記載の例：`hf download AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF --include "DeepSeek-V4.1-Flash-1214-GSQ-RCO-Q2_K-Fast-*-of-00007.gguf" --local-dir ds-unc` に続けて、`llama-server -m ds-unc/DeepSeek-V4.1-Flash-1214-GSQ-RCO-Q2_K-Fast-00001-of-00007.gguf -ngl 99 --jinja -c 8192` を実行する。これは配布者の記載手順であり、ここでは実用・再現性を独立確認していない。

## 変更履歴

- 2026-12-15: 初回登録

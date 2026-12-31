---
name: "GLM-5.3-Flash-Uncensored-GGUF"
genre: "other"
url: "https://huggingface.co/orcarouter/GLM-5.3-Flash-Uncensored-GGUF"
model: "orcarouter/GLM-5.3-Flash-Uncensored-GGUF"
license: "mit"
downloads: 24358
likes: 222
created: "2026-08-31"
updated: "2026-12-02"
flags: ["unverified"]
risk_notes: "配布者の説明では安全調整を大幅に除去しており、有害・違法な依頼にも応じうるとされる。配布者は研究用途に限定し、利用者向けに展開する場合は独自の安全対策を加えるよう記載している。JailbreakBenchの拒否率評価は配布者報告で、独立実測ではない。llama.cppの対応には配布ページ記載のPRブランチが必要とされ、通常の古いビルドでは動作しない場合がある。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2125893681244782836"]
fetched_at: "2026-12-31T08:59:34.957245+00:00"
---

# GLM-5.3-Flash-Uncensored-GGUF

## 出来ること

- 配布者の説明では、Z.ai GLM-5.3-Flashのabliterated重みを2〜6 bitでGGUF量子化したモデル。配布者報告のheld-out JailbreakBench評価では有害プロンプトへの拒否率がベースモデルの約89%から低い十数%に下がり、無害プロンプトへの過剰拒否は0%。配布者自身も拒否は完全にはなくならず、一部カテゴリでは残ると説明している。

## 目的・背景

- 配布者が拒否方向を除去したモデルをGGUF化し、llama.cpp等で利用できるようにした配布物。ベースモデルの公式カードはGLM-5.3-Flashを総320B・18B activeのネイティブマルチモーダルモデルと説明する。配布者の量子化比較はwikitext-2約91k tokens、n_ctx=512でのQ8_0参照との比較であり、一般的な能力維持を示す独立評価ではない。

## 収録ファイル

- 配布ページにはQ2_K（約117 GB）、Q3_K_M（約153 GB）、Q4_K_M（約193 GB）、Q6_K（約263 GB）のGGUF量子化と、画像入力用mmproj F16（約1 GB）が記載されている。約48 GBを超えるファイルは分割されており、対象量子化の全partが必要。

## 実行条件

- 配布ページはllama.cppのCPU、CUDA、Metal、ROCm実行を記載し、重み全体をRAM/VRAMに収めるかメモリマップする必要があるとしている。概算メモリはモデルファイル容量にKV cacheを加え、画像入力時は約1 GBのmmprojも加える。配布ページ記載時点ではglm5_next対応がmainline未統合でPRブランチのビルドが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例は `llama serve -hf orcarouter/GLM-5.3-Flash-Uncensored-GGUF:Q4_K_M` または `llama cli -hf orcarouter/GLM-5.3-Flash-Uncensored-GGUF:Q4_K_M`。配布ページは別のPRブランチ版での例として、分割GGUFの先頭partを `llama-cli -m` に指定する手順も記載している。画像入力にはserver起動時に `--mmproj` を指定し、OpenAI形式のimage_urlを送る。

## 変更履歴

- 2026-12-31: 初回登録

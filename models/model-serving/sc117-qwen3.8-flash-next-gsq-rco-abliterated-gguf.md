---
name: "SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF"
genre: "model-serving"
url: "https://huggingface.co/SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF"
model: "SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF"
license: "apache-2.0"
downloads: 3540045
likes: 1103
created: "2026-10-02"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "投稿文の「完全無料」「登録・カード不要」はこのモデルカードでは確認できない。モデルカードは拒否方向を除去し、信頼できる組み込みガードレールがなく有害・違法・危険な要求に応じる可能性があると説明している。挙動確認は配布者による小規模なスポットチェックのみで、大規模評価ではない。性能値もStrata上のデュアルGPU構成による配布者の報告で、llama.cpp等の性能を示すものではない。実用・再現性は未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:11:52Z"
---

# SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF

## 出来ること

- Qwen3.8-Flash-Nextを基にした、abliteration済みGGUF量子化モデル。モデルカードによると、拒否方向を除去した重みを既存のGSQ-RCO量子化へ移植したもので、IQ3_S、IQ3_XXS、IQ2_XS、Q2_0の各ティアを収録。配布者は、内蔵の安全ガードレールが信頼できず危険な要求に応じる可能性があると説明している。

## 目的・背景

- 配布者は、元のGSQ-RCO量子化を維持しながら、144個のテンソルをabliteration済み重みに置き換える構成と説明。モデルカード記載の挙動確認は少数プロンプトのスポットチェックであり、広範な性能・安全性評価を示すものではない。

## 収録ファイル

- モデルカード記載では各ティアは2つのGGUFシャードで構成され、n-gram埋め込みシャードは全ティアで共通。ほかに共有の画像投影器やMTPドラフトヘッド等がある。総ダウンロードサイズはティアによって異なる（モデルカード記載: 約76–84 GB）。

## 実行条件

- モデルカードには、Windows/macOS/Linux向けのllama.cpp導入例と、vLLM、Ollama、Docker Model Runner等での起動例がある。必要メモリや適合ハードウェアは選択する量子化ティア、コンテキスト長、実行環境によって異なる。カードの実行例・性能記載は対象環境で独立検証されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載のllama.cpp例（Windows）: `winget install llama.cpp` の後、`llama serve -hf SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF:IQ2_XS` でローカルOpenAI互換サーバーを起動するか、`llama cli -hf SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF:IQ2_XS` でCLIから実行する。これは配布者の掲載手順で、実行確認済みを意味しない。

## 変更履歴

- 2026-12-15: 初回登録

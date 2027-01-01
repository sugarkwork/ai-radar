---
name: "Xylolabs/Qwen3.6-35B-A3B-GGUF"
genre: "other"
url: "https://huggingface.co/Xylolabs/Qwen3.6-35B-A3B-GGUF"
model: "Xylolabs/Qwen3.6-35B-A3B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の16GB向けIQ3_Sという記載は、モデルカードの推奨表（16 GB: IQ3_XXS、64K）と一致しない。IQ3_Sは同カードの評価表で12.993 GB・Mean KL 0.105216と記載されているが、投稿の「4Kテキスト推奨」はカードで確認できなかった。必要メモリ表は作者掲載の目安で、個別環境での実行を独立検証したものではない。"
downloads: 51928
likes: 2
created: "2026-11-14"
updated: "2026-12-31"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2137671598106615890"]
fetched_at: "2027-01-01T17:49:38Z"
---

# Xylolabs/Qwen3.6-35B-A3B-GGUF

## 出来ること

- Qwen/Qwen3.6-35B-A3Bを量子化したGGUF重みを提供する。モデルカードには量子化ごとのファイル容量と、同一モデルのBF16 GGUFを基準にしたWikiText-2および保留テキストでのMean KLが掲載されている。これは作者記載の量子化差の評価であり、一般的なタスク性能や品質全体を示すものではない。

## 目的・背景

- llama.cpp向けのQwen3.6-35B-A3B量子化モデル。作者は量子化ファイルを容量・KVキャッシュ・1 GBのバッファに収まる条件で比較し、サイズごとの候補を提示している。

## 収録ファイル

- 複数のGGUF量子化ファイルを配布。モデルカードの評価表にはIQ1_SからQ8_0までの種類、ファイル容量、Mean KL等が記載されている。

## 実行条件

- モデルカード掲載の作者目安は、12 GBでIQ2_XXS・64K、16 GBでIQ3_XXS・64K、24 GBでQ4_K_M・32K、32 GBでQ6_K・64K、48 GB以上でQ8_0・256K。各条件は作者のKVキャッシュと1 GBバッファ込みの適合目安。llama.cpp、vLLM、Ollama、Docker Model Runner等の起動例が掲載されている。実機での動作確認はこの調査では行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには、たとえばllama.cppで `llama-cli -hf Xylolabs/Qwen3.6-35B-A3B-GGUF:Q4_K_M -ngl 99` を実行する例がある。llama.cppのサーバー起動、vLLMのserve、Ollamaのrun、Docker Model Runnerのrunも同カードに掲載。

## 変更履歴

- 2027-01-01: 初回登録

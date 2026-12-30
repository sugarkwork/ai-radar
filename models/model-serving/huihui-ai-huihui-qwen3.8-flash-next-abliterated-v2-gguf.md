---
name: "Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF"
genre: "model-serving"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF"
model: "huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "作者は安全フィルタリングが大幅に低減され、安全性の最適化が十分でないと説明している。出力品質や安全性の独立評価、および各量子化版の実行環境要件は確認できていない。"
downloads: 1538595
likes: 409
created: "2026-10-11"
updated: "2026-11-09"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/AIExplorerTim/status/2125829660537942299"]
fetched_at: "2026-12-30T19:12:34Z"
---

# Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF

## 出来ること

- Qwen3.8-Flash-Nextを基に拒否応答を減らすabliterationを施したと作者が説明するGGUFモデル。小説執筆・プログラミングに適すると作者は記載しているが、独立した性能評価は確認していない。

## 目的・背景

- モデルカードは、TransformerLensを使わずにLLMの拒否応答を取り除く粗い概念実証として作成したと説明している。作者によると、この版ではabliterationの重点を調整し、どのexpertもablatedしていない。

## 収録ファイル

- 複数の量子化バリエーションを配布。モデルカードにはIQ2_XS、IQ3_XXS、IQ3_S、UD-IQ4_XS、UD-Q4_K_XL、UD-Q5_K_XL、UD-Q6_K_XL、Q8_0などの記載がある。個々のファイルサイズ表記には不整合が見られるため、実際の容量は配布ページのファイル一覧で確認すること。

## 実行条件

- モデルカードは最新のllama.cppを使う例を掲載し、UD-Q4_K_XLのGGUFファイルを指定してコンテキスト長262144で起動するコマンドを示す。量子化版ごとの必要メモリや対応ハードウェアは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例: `llama-cli -m huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF/UD-Q4_K_XL/Qwen3.8-Flash-Next-UD-Q4_K_XL-00001-of-00004.gguf -c 262144`。作者は、無検閲化により不適切・センシティブな出力が生じうるため、監視と手動確認を推奨している。

## 変更履歴

- 2026-12-30: 初回登録

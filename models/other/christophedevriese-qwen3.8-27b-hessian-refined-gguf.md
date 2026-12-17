---
name: "Qwen3.8-27B Hessian-refined Unsloth Q4_K_XL GGUF"
genre: "other"
url: "https://huggingface.co/christophedevriese/Qwen3.8-27B-Hessian-Refined-GGUF"
model: "christophedevriese/Qwen3.8-27B-Hessian-Refined-GGUF"
license: "不明（モデルカードにライセンス表示を確認できず。上流モデルのライセンスと再配布条件の確認を促している）"
flags: ["unverified"]
risk_notes: "モデルカード上でライセンス表示を確認できず、再配布条件は不明。作者自身が評価を予備的とし、一般的なモデル品質の向上を示すものではないと明記している。"
downloads: 344
likes: 2
created: "2026-11-12"
updated: "2026-11-12"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/ai_hakase_/status/2121818983514968418"]
fetched_at: "2026-12-17T13:13:51Z"
---

# Qwen3.8-27B Hessian-refined Unsloth Q4_K_XL GGUF

## 出来ること

- Qwen3.8-27Bを基にしたGGUF形式のモデル。配布元カードに、llama.cppでのサーバー起動・CLI推論、Ollamaなどでの利用例が掲載されている。作者の評価では、BF16相対の短文脈KLダイバージェンスが元の量子化モデルより13.23%低下した一方、WikiText-2 validation perplexityは0.22%上昇。小規模なコーディング評価でも信頼できる品質向上は示されていない。作者は一般的なモデル品質の13%向上として扱わないよう明記している。

## 目的・背景

- 作者 Christophe Devriese による、Unslothの既存Qwen3.8-27B UD-Q4_K_XL GGUFに対する実験的な量子化後調整。新たにBF16から量子化したものではなく、元の量子化コードをBF16重みと活性のHessian近似で調整する手法と説明されている。

## 収録ファイル

- モデルカード記載のチェックポイントは16.45 GiB（17,659,407,552 bytes）、元ファイルとの差は+288 bytes。形式はUD-Q4_K_XL。

## 実行条件

- モデルカードはCUDA対応llama.cppでのテキスト生成推論と、llama.cppのOpenAI互換APIを使うOpen WebUIでの試験を記載している。ハードウェア要件や他の推論エンジンでの同等性は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例（macOS/Linux）: `curl -LsSf https://llama.app/install.sh | sh` の後、`llama serve -hf christophedevriese/Qwen3.8-27B-Hessian-Refined-GGUF:UD-Q4_K_XL` でサーバーを起動するか、`llama cli -hf christophedevriese/Qwen3.8-27B-Hessian-Refined-GGUF:UD-Q4_K_XL` でCLI推論する。Windowsの掲載例は `winget install llama.cpp`。いずれもカード記載の手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-17: 初回登録

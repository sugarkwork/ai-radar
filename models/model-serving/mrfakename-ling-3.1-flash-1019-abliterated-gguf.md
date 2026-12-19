---
name: "Ling-3.1-flash-1019 (abliterated) — GGUF"
genre: "model-serving"
url: "https://huggingface.co/mrfakename/Ling-3.1-flash-1019-abliterated-GGUF"
model: "mrfakename/Ling-3.1-flash-1019-abliterated-GGUF"
license: "mit"
downloads: 9820
likes: 2
created: "2026-10-28"
updated: "2026-11-29"
flags: ["malicious", "unverified"]
risk_notes: "モデルカードに「This model will comply with harmful requests.」と明記されている。これは作者によるモデル特性の説明であり、独立検証ではない。 作者は有害な依頼にも応答すると明記。量子化ごとの必要メモリや実際の動作・性能は独立検証していない。READMEに示されたファイル規模はQ3_K_M 272 GB、Q4_K_M 346 GB、Q6_K 470 GB、Q8_0 608 GB。"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2122078789715014060"]
fetched_at: "2026-12-19T21:16:18Z"
---

# Ling-3.1-flash-1019 (abliterated) — GGUF

## 出来ること

- Ling-3.1-flash-1019を元に、作者が拒否に関わる方向を編集したと説明するGGUF量子化モデル。モデルカードによると合計560B、アクティブ25Bパラメータ。作者は有害な依頼にも応答すると説明している。

## 目的・背景

- 作者は、元モデルの拒否挙動が複数の層にあると測定し、その一部を編集したと説明している。これは作者の記述であり、独立した再現・評価結果ではない。

## 収録ファイル

- READMEにはQ3_K_M、Q4_K_M、Q6_K、Q8_0の量子化が記載され、各量子化は複数シャードに分割されるとある。記載サイズは順に272 GB、346 GB、470 GB、608 GB。

## 実行条件

- 作者によると、bailingmoe3対応のllama.cppが必要。モデルカードは、最初のGGUFシャードを指定するとllama.cppが一式を読み込むと説明している。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README掲載の例: `hf download mrfakename/Ling-3.1-flash-1019-abliterated-GGUF --include "Q4_K_M/*" --local-dir .`。作者は量子化ファイルが分割されているため、実行時は対象量子化の先頭シャードを指定すると説明している。

## 変更履歴

- 2026-12-19: 初回登録

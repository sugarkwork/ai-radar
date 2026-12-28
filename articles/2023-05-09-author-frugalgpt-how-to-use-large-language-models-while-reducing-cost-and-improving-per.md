---
name: "FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance"
genre: "article"
url: "https://arxiv.org/abs/2305.05176"
published: "2023-05-09"
flags: ["unverified"]
risk_notes: "投稿文はCopilot Fusionや複数モデルの動的編成と結び付けて紹介しているが、この対象論文はFrugalGPTのLLM cascadeに関する研究であり、Copilot Fusionの仕様や実装を裏付ける資料ではない。最大98%のコスト削減等は論文著者の実験報告で、利用環境一般での再現を示すものではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/htGGOtRE3586939/status/2130605477117788641"]
fetched_at: "2026-12-28T16:27:22.838298+00:00"
---

# FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance

## テーマ

- 有料で利用する大規模言語モデルの推論コストを抑えながら、出力性能を保つ方法を扱う研究論文。

## 著者の主張

- 著者らはprompt adaptation、LLM approximation、LLM cascadeの3種類のコスト削減方策を説明し、クエリごとに使うLLMの組み合わせを学習するカスケード方式FrugalGPTを提案している。arXiv掲載の要旨では、実験で最良の単一モデルと同等の性能を最大98%低いコストで得た場合や、同じコストでGPT-4を4%上回る精度を得た場合が報告されている。これらは論文著者による実験結果の記述。

## 裏取り・注意点

- 一次資料はarXiv掲載の論文情報と要旨。投稿文にあるCopilot Fusionの紹介とは別の研究であり、同製品の仕組みを示す資料としては扱えない。コスト削減・精度の数値は論文中の実験条件に依存し、一般のモデル、価格、タスクで同じ結果になることは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文ページ: https://arxiv.org/abs/2305.05176

## 変更履歴

- 2026-12-28: 初回登録

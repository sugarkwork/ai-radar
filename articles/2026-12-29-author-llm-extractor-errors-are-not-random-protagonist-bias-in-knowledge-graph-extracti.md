---
name: "LLM Extractor Errors Are Not Random: Protagonist Bias in Knowledge Graph Extraction"
genre: "rag"
url: "https://arxiv.org/abs/2612.47326"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "性能値は論文著者による評価の報告であり、独立再現を確認していない。著者らはBioREDでQwen3.5-27BのF1が標準的なファインチューニング比で0.07改善し、supporting-entity precisionが0.54から0.68になったと報告している。適用先や別データでの効果は未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138783276601094191"]
fetched_at: "2027-01-01T12:27:25.425645+00:00"
---

# LLM Extractor Errors Are Not Random: Protagonist Bias in Knowledge Graph Extraction

## テーマ

- LLMによる文献からの知識グラフ抽出において、文書中で頻繁に言及される中心的な対象（protagonist）に関わる関係より、supporting entities同士の関係が抽出されにくいという偏りを分析した研究。

## 著者の主張

- 著者らは、抽出誤りが独立なノイズではなく、対象の文書内での役割、タイトルとの関係、言及頻度、文脈に沿って構造化されると主張する。関係の提案と選別を分け、文書を文ごとに読み直して候補を出し、局所的な根拠で裏付けられる候補だけを選ぶ evidence-anchored 手法を提示。BioRED上のQwen3.5-27Bでは、標準的なファインチューニング比でF1が0.07改善し、supporting-entity precisionが0.54から0.68になったと報告している。これらは論文内の著者評価。

## 裏取り・注意点

- arXivの論文要旨と書誌情報を確認。要旨は手法の概要とBioRED上の著者評価を記載している。別データや実運用環境での効果、独立再現は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv:2612.47326, “LLM Extractor Errors Are Not Random: Protagonist Bias in Knowledge Graph Extraction” — https://arxiv.org/abs/2612.47326

## 変更履歴

- 2027-01-01: 初回登録

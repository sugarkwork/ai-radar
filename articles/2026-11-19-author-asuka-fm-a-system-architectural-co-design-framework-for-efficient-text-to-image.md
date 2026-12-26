---
name: "Asuka-FM: A System-Architectural Co-Design Framework for Efficient Text-to-Image Pretraining on Consumer Hardware"
genre: "article"
url: "https://arxiv.org/abs/2611.26437"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "訓練時間、費用、ベンチマーク値、設計による効果は論文著者の報告であり、独立検証は確認していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124082145970790798"]
fetched_at: "2026-12-26T11:52:13.327629+00:00"
---

# Asuka-FM: A System-Architectural Co-Design Framework for Efficient Text-to-Image Pretraining on Consumer Hardware

## テーマ

- 民生GPUでText-to-Image用Diffusion Transformerを事前学習するためのシステム設計とモデル構成。

## 著者の主張

- 著者らは、約206Mパラメータのdual-stream DiTを単一のコンシューマーGPUで約160 GPU時間、55米ドル未満で事前学習できると報告している。提案内容にはAdaLN-free構成、SPRINTによる系列の疎化、aspect-normalized RoPEとshifted square crop、Patch Detailer Headを用いたpixel adaptationが含まれる。性能値や計算効率は論文内の著者報告。

## 裏取り・注意点

- arXivの論文本文に設計と実験報告が掲載されている。訓練条件や結果の独立再現・実機検証は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文](https://arxiv.org/abs/2611.26437)

## 変更履歴

- 2026-12-26: 初回登録

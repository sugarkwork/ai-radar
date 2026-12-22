---
name: "Do You See What You Draw? A Semantic Closed-Loop Framework for Holistic Evaluation of Unified Multimodal Models"
genre: "article"
url: "https://arxiv.org/abs/2608.11907"
published: "2026-08-12"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2135057118390550657"]
fetched_at: "2026-12-21T17:28:48.934626+00:00"
---

# Do You See What You Draw? A Semantic Closed-Loop Framework for Holistic Evaluation of Unified Multimodal Models

## テーマ

- 統合マルチモーダルモデル（UMM）の画像理解と画像生成を、別々の能力評価に分けず、一連の閉ループとして評価するSelf-Generative-Understanding（SGU）方式を提案する研究論文。

## 著者の主張

- 著者らの提案手順では、評価ベンチマークの画像をモデルに説明させ、その説明だけから画像を再生成し、再生成画像を使って元の質問に回答させる。最終回答を既存ベンチマークの正解と照合してSGUスコアを算出し、元画像での直接回答スコアも参照値として示す。論文はMMStar、MMBench、MathVista、OCR-VQAの4ベンチマークと6モデルで評価したと報告し、独立した理解・生成の評価では見えにくい統合過程の性能差を測れると主張している。

## 裏取り・注意点

- 手順と実験結果は論文本文に記載された著者らの報告であり、ここでは独立した再現実験や実用性の確認はしていない（unverified、実用・再現性未確認）。スコアは元画像での理解、説明への情報保持、画像生成、再生成画像上での回答を合わせた評価であり、単独の画像生成品質や一般的な実用性能を直接示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文の要旨、手法（§3）、実験設定・結果（§4）。

## 変更履歴

- 2026-12-22: 初回登録

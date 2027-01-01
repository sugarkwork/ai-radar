---
name: "Leveraging Large Multimodal Models for Road Safety Assessment: Data Mining and Risk Profiling Using Street-Level Imagery"
genre: "article"
url: "https://arxiv.org/abs/2612.45726"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "著者らはSunburyなどでの評価結果を報告しているが、独立再現は未確認。論文自身も、連続スコアの中間値に校正済みの採点基準がないこと、知覚的な明瞭度や横断歩道スコアの注釈者との一致が低いことを記載している。関連性や因果効果を一般化せず、報告された対象地域・条件の範囲で読む必要がある。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138839189651157139"]
fetched_at: "2027-01-01T05:07:23.619839+00:00"
---

# Leveraging Large Multimodal Models for Road Safety Assessment: Data Mining and Risk Profiling Using Street-Level Imagery

## テーマ

- 街路レベル画像から道路環境の安全関連指標を抽出し、過去の事故データと組み合わせて分析する方法を扱う研究論文。

## 著者の主張

- 著者らは、Google Street View APIで道路区間の前後向き画像を取得し、Gemini 2.5 Flashにスキーマ付きプロンプトを与えて道路種別などの分類値と8種類の安全関連スコアをJSON形式で抽出する手順を記載している。抽出特徴を事故データと組み合わせ、事故コストや負傷事故の発生について予測モデルを評価したと報告。

## 裏取り・注意点

- 論文本文に画像取得、プロンプト・JSONスキーマ、特徴抽出、評価の手順が記載されている。著者らは複数地域のデータやモデルを使った評価結果を報告しているが、独立再現は確認していない。論文によれば連続スコアは0と100の端点説明のみで、中間値にプロンプト指定の採点基準はなく、知覚的な明瞭度や横断歩道スコアは1人の注釈者との一致が低かった。関連性の分析は因果効果を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本体（v1、2026-12-29公開）: https://arxiv.org/html/2612.45726v1
要旨・公開履歴: https://arxiv.org/abs/2612.45726

## 変更履歴

- 2027-01-01: 初回登録

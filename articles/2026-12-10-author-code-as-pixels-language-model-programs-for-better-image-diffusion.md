---
name: "Code as Pixels: Language Model Programs for Better Image Diffusion"
genre: "image-gen"
url: "https://arxiv.org/abs/2612.17346"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "論文およびREADMEに記載された手法・評価は著者側の報告であり、独立した再現・実用検証は未確認。評価結果は論文記載のベンチマーク条件に基づく。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132644826164130003"]
fetched_at: "2026-12-26T12:10:40.987046+00:00"
---

# Code as Pixels: Language Model Programs for Better Image Diffusion

## テーマ

- Code as Pixels は、画像生成・編集で文字、個数、配置などを明示的に制御しにくい課題に対し、拡散・flow-matchingモデルと画素空間のコード編集を組み合わせる学術研究。

## 著者の主張

- 著者らは、学習済み生成モデルを追加学習せず、中間時点の画像推定をデコードしてコーディングエージェントに画素を確認・編集させ、編集領域を再エンコードしてデノイズする枠組みを提案している。論文要旨では、単回のテキスト画像生成で7ベンチマーク中6つにおいてオープンソース手法の最高成績を達成したと報告。

## 裏取り・注意点

- 論文ページの要旨と公開日を確認。公式実装READMEには、T2Iの中間軌跡プレビュー、Pythonによる画素編集、マスク付きlatent再投入、画像編集の反復手順と実行例が記載されている。READMEではPython 3.10以上とCUDA対応NVIDIA GPUを要件としており、バックボーンごとのVRAM・認証条件も異なる。ベンチマーク数値や効果は著者側の報告で、独立検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日: https://arxiv.org/abs/2612.17346
公式実装README（手順・実行条件・著者報告の評価表）: https://github.com/Hongyang-Du/code_as_pixels

## 変更履歴

- 2026-12-26: 初回登録

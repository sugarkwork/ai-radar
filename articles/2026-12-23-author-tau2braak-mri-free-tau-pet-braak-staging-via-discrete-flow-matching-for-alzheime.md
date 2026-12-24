---
name: "Tau2Braak: MRI-Free Tau-PET Braak Staging via Discrete Flow Matching for Alzheimer's Disease"
genre: "article"
url: "https://arxiv.org/abs/2612.38638"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "精度などの数値は論文著者による評価報告であり、独立した再現・検証は確認していない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136162766410903579"]
fetched_at: "2026-12-24T18:18:03.566914+00:00"
---

# Tau2Braak: MRI-Free Tau-PET Braak Staging via Discrete Flow Matching for Alzheimer's Disease

## テーマ

- Tau-PET画像だけを入力として、アルツハイマー病のBraak段階を推定するTau2Braakを提案する研究論文。arXiv掲載の本文・要旨を確認。

## 著者の主張

- 著者らは、Discrete Flow MatchingでPET画像から解剖学的候補を生成し、候補ごとのルール判定を集約する手法を説明している。ルール判定が一致しない場合はMRIでの確認対象として扱い、合成Tau-PET画像で学習データを補う構成も示す。著者らの評価では、2施設の167スキャンを用いた5分割交差検証で7段階分類精度84.9%、4クラス分類精度89.6%。追加データセットでの評価値も要旨に記載されている。

## 裏取り・注意点

- 手法と数値はarXiv論文に記された著者らの報告。独立した再現や臨床運用での確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.38638

## 変更履歴

- 2026-12-24: 初回登録

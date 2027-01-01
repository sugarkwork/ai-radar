---
name: "Bio-MATR: Rhythm-Aware Spectral Encoding and Sensitivity-Guided Reconstruction for EEG Representation Learning"
genre: "article"
url: "https://arxiv.org/abs/2612.46472"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "実験結果は論文著者の報告であり、独立した再現・検証は確認していない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138845238026199181"]
fetched_at: "2027-01-01T05:05:03.917864+00:00"
---

# Bio-MATR: Rhythm-Aware Spectral Encoding and Sensitivity-Guided Reconstruction for EEG Representation Learning

## テーマ

- EEGの時間的な波形形状と周波数構造を同時に扱う表現学習手法 Bio-MATR を提案する研究論文。

## 著者の主張

- 論文では、周波数帯ごとのチャネル依存を扱う Rhythmic Spectral Attention、マルチスケール残差経路、波形再構成用の Temporal Convolutional Attention を組み合わせた非対称エンコーダ・デコーダを提案している。Time-Frequency Consistency 目的関数は、スペクトル再構成と感度に基づく再構成誤差へのペナルティを組み合わせると説明されている。著者は、TUEVのてんかん性イベント分類およびAPAVA・ADFTDの認知症関連分類で、macro-F1がそれぞれ92.51%、84.27%、50.91%となり、比較対象中の最良ベースラインを上回ったと報告している。

## 裏取り・注意点

- arXivの論文ページで2026-12-29の投稿日、著者、要旨、手法の概要、著者報告の評価値を確認。評価値は独立実測ではなく論文中の報告として記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.46472

## 変更履歴

- 2027-01-01: 初回登録

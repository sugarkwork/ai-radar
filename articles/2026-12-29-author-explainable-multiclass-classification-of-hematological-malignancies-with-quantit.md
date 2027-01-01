---
name: "Explainable Multiclass Classification of Hematological Malignancies with Quantitative Attribution Analysis"
genre: "article"
url: "https://arxiv.org/abs/2612.46177"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "記載された精度・説明評価は論文著者の報告であり、独立実測ではない。臨床での有効性や実用性はこの資料から確認できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138840653366809005"]
fetched_at: "2027-01-01T05:07:06.333353+00:00"
---

# Explainable Multiclass Classification of Hematological Malignancies with Quantitative Attribution Analysis

## テーマ

- 血液悪性腫瘍の顕微鏡画像を7カテゴリに分類する深層学習と、モデル説明手法の定量評価を扱う研究論文。

## 著者の主張

- 著者らは、5つの公開コレクションから構成した32,715枚の画像でGoogLeNet、ResNet-50、EfficientNet-B0を評価したと報告。4,909枚のテスト画像ではResNet-50の正解率98.68%、macro-F1 98.49%と記載している。また、175枚のクラス均衡テスト画像でGrad-CAM、Grad-CAM++、LIME、SHAP-BPTをinsertion/deletion指標により比較し、最良の指標値はモデル構成によって異なったとしている。

## 裏取り・注意点

- arXivの論文ページで題名、著者、要旨、投稿日を確認。数値と評価結果は論文本文における著者の報告であり、独立に再現・検証した結果ではない。論文ページの要旨からは、臨床利用での有効性や再現に必要な実装・データ条件の全容までは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.46177

## 変更履歴

- 2027-01-01: 初回登録

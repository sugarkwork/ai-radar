---
name: "WeLM-Image: A Unified Image Generation Model towards Visual Intelligence"
genre: "article"
url: "https://arxiv.org/html/2611.07392v1"
published: "2026-11-05"
flags: ["unverified"]
risk_notes: "性能順位や処理時間は論文著者による報告で、独立検証は未確認。論文はWeLM-Imageの単一GPU運用を説明しているが、一般利用者向けの配布物や実行手順は確認できない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2119672839364063259"]
fetched_at: "2026-12-04T10:35:43.931689+00:00"
---

# WeLM-Image: A Unified Image Generation Model towards Visual Intelligence

## テーマ

- WeLM-Imageの画像生成・編集モデル設計、学習データと学習手順、推論効率、ベンチマーク評価を記述したWeChat Vision（Tencent Inc.）の技術報告。

## 著者の主張

- 論文は、テキストからの画像生成、指示に基づく画像編集、複数画像を参照する合成を一つのモデルで扱うと説明する。Mixture-of-TransformersとMixture-of-Expertsを用い、WeLM-Image-TurboはNVIDIA H20 1基で8ステップの1024×1024画像生成を4.98秒で行うと報告している。

## 裏取り・注意点

- arXiv掲載の論文本体で、モデル構成、評価表、速度測定の説明を確認した。ベンチマーク順位と速度は著者らの評価報告であり、ここでは独立実測していない。論文に記された単一GPU構成は著者の運用条件で、一般向け配布・利用可能性や必要環境の手順を示すものとは限らない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨・公開日: https://arxiv.org/html/2611.07392v1

## 変更履歴

- 2026-12-04: 初回登録

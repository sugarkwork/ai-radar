---
name: "Building on Nemotron 3.5 Parse: Open Data, Fine-Tuning, and Faster Inference"
genre: "article"
url: "https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "記事に記載された実験結果・性能値は著者側の報告であり、独立した再現確認ではない。記事の手順を別環境・独自データで実行した場合の実用性や再現性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126473650329243808"]
fetched_at: "2027-01-02T01:54:16.321865+00:00"
---

# Building on Nemotron 3.5 Parse: Open Data, Fine-Tuning, and Faster Inference

## テーマ

- NVIDIA Nemotron 3.5 Parseの学習データと微調整手順、推論方法を紹介する技術記事。

## 著者の主張

- 著者らは、チャート合成データ9.98M例、テーブル合成データ1M例、多言語OCR合成データ7.9M例を公開したと説明する。SFTで文書理解を学習し、GRPOを用いたRLVRで抽出の一貫性や完了品質を改善する方法を示している。また、独自文書への適用では画像とラベルのペア、検証器を用意し、NeMo AutomodelのSFT、NeMo RLのGRPO、vLLMで候補回答を生成するレシピを案内する。性能比較や歯科フォームの成功率は、記事に記載された著者側の開発実験・評価条件による報告。

## 裏取り・注意点

- 記事には具体的な学習工程と独自データへ適用するための手順があり、記事自体をナレッジの出典として登録。記載された性能・評価結果を独立実測とみなさず、別環境での実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料（記事本文、著者・公開日、手順、著者報告の評価値）: https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin

## 変更履歴

- 2027-01-02: 初回登録

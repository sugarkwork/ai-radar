---
name: "FMT: Lossless Image Compression in a Fixed Number of Parallel Steps"
genre: "article"
url: "https://arxiv.org/abs/2611.23108"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "性能値は著者の報告。比較対象の実装・GPU・画像集合に依存し、他環境で同じ倍率が得られるかは未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123453751914819922"]
fetched_at: "2026-12-25T04:09:13.885451+00:00"
---

# FMT: Lossless Image Compression in a Fixed Number of Parallel Steps

## テーマ

- Ammar Aliによる可逆画像圧縮形式FMT（Fixed-step Multiscale Tree）の研究。粗い画素格子から段階的に画素を予測し、補正値で元画像をビット単位で復元する。

## 著者の主張

- 同じ段階の画素は以前の段階の画素にのみ依存するため、GPUでまとめて予測できる。並列rANSストリームで補正値を復号する。著者はKodak画像とA100を使った比較で、大規模ネットワーク版が比較対象の学習型コーデックより9～61倍高速で、ファイルサイズも同等以下だったと報告する。ネットワークを使わない版は、試験したNVIDIA HTJ2K実装よりサイズと速度の両面で優位だったという。

## 裏取り・注意点

- 論文は予測段階数を固定する設計を説明している。画像が大きくなれば各段階の処理量は増える。高速版、固定予測版、画像ごとに調整するニューラル版で圧縮方法や符号化コストが異なる。本文4節および補足S6に測定条件と比較上の注意がある。性能値は独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv初版（2026-11-17）。論文情報 https://arxiv.org/abs/2611.23108 本文 https://arxiv.org/html/2611.23108

## 変更履歴

- 2026-12-25: 初回登録

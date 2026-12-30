---
name: "Eliminating Classifier-Free Guidance in Diffusion Transformers with One Linear Layer"
genre: "article"
url: "https://arxiv.org/abs/2612.44509"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "unverified：記載された評価値・速度は著者らの論文内報告であり、独立した実機検証は未確認。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138168208410460167"]
fetched_at: "2026-12-30T15:55:44.415459+00:00"
---

# Eliminating Classifier-Free Guidance in Diffusion Transformers with One Linear Layer

## テーマ

- Diffusion TransformerでClassifier-Free Guidance（CFG）の条件付き・無条件の二重計算を避ける手法、Input Linear Layer（InL）。

## 著者の主張

- 著者らは、凍結したバックボーンの入力に線形層を加え、正規化した深層特徴を入力へ戻すことでCFGを使わないサンプリングを行うと説明している。InLを直接MSEで学習する代わりに、学習中のみ上半分に2つの一時ショートカットを追加して学習し、推論時に取り除く。前ステップの深層特徴をキャッシュして再利用し、NステップをN回のモデル評価で実行する。著者らのImageNet-256実験ではDiT-XL/2で250 NFEのInLがFID 1.76、500 NFEのCFGがFID 2.16。単一H100で250ステップのノイズ除去時間はInLが143.0 ms/img、500 NFE CFGが283.3 ms/imgと報告されている。これらは論文内の著者報告値。

## 裏取り・注意点

- 論文本文には方式の構成、学習・推論の擬似コード、比較条件が掲載されている。確認できたのは論文の記載であり、独立した再現や実機計測は未確認。数値はDiT-XL/2、ImageNet-256、単一H100、250ステップのInLと500 NFE CFGという論文記載の条件に限られ、他モデルや環境で同じ速度・品質になることは示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Bocheng Li、Linli Xu, “Eliminating Classifier-Free Guidance in Diffusion Transformers with One Linear Layer,” arXiv:2612.44509v1。arXiv掲載の論文本文。

## 変更履歴

- 2026-12-30: 初回登録

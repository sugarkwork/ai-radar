---
name: "GaussianRenderFormer | 3D Gaussian Splattingをラスタライズせずニューラルネットワークで直接描画する研究技術！"
genre: "article"
url: "https://3dnchu.com/archives/gaussianrenderformer/"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "記事本文を直接取得できず、記事内の説明全体は確認できていない。公式READMEの手順と仕様は確認済みだが、記事固有の詳細や実用性は独立検証していない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ymt3d/status/2138603467581346201"]
fetched_at: "2027-01-01T02:01:09.018697+00:00"
---

# GaussianRenderFormer | 3D Gaussian Splattingをラスタライズせずニューラルネットワークで直接描画する研究技術！

## テーマ

- Shahaf Valencia Levy氏とSagie Benaim氏による、3D Gaussian SplattingのデータをTransformerで直接描画する研究「GaussianRenderFormer」の紹介。記事の紹介文では、コードと学習済みモデルの公開を案内している。

## 著者の主張

- 記事の紹介文では、ガウシアンデータとカメラから画像を生成し、未学習の3Dモデルでも検証した研究として説明している。従来のラスタライズより速度が遅いという投稿者の記述もある。

## 裏取り・注意点

- 研究者の公式READMEでは、3DGS形式のPLYをHDF5へ変換して推論する手順を掲載。Linux、NVIDIA GPU、Python 3.12が必要で、入力は約20,000ガウシアンに整え、カメラ距離1.15〜2.45、視野角45度を推奨条件としている。公式評価では、未学習の300オブジェクトに対するPSNRがGaussianFormer 38.08 dB、同じ入力をgsplatでラスタライズした場合44.02 dB。これらは著者らがREADMEに記載した評価値で、独立実測ではない。公式README記載のコードと重みのライセンスはMIT。学習データ中の各3Dオブジェクトは元の作者のライセンスを保持する。記事の紹介内容を実機で再現・検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [3dnchu掲載記事](https://3dnchu.com/archives/gaussianrenderformer/)。照合資料：[公式GitHub README](https://github.com/SVLwoof/gaussianformer)、[著者らのarXiv論文](https://arxiv.org/abs/2611.05593)。

## 変更履歴

- 2027-01-01: 初回登録

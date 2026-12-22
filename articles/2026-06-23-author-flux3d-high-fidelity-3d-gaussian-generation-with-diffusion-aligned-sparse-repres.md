---
name: "FLUX3D: High-Fidelity 3D Gaussian Generation with Diffusion-Aligned Sparse Representation"
genre: "article"
url: "https://arxiv.org/abs/2606.24874"
published: "2026-06-23"
flags: ["unverified"]
risk_notes: "論文の生成実験は既知の疎ボクセル配置を前提とし、条件画像に24視点のレンダリングを用い、8基のNVIDIA A100で実施したと記載されている。一般利用者向けの配布・実行手順や実用環境での再現性は、この論文ページからは確認できない。unverified。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135054757232263450"]
fetched_at: "2026-12-21T17:31:30.887559+00:00"
---

# FLUX3D: High-Fidelity 3D Gaussian Generation with Diffusion-Aligned Sparse Representation

## テーマ

- 疎ボクセル表現を使った単一画像からの3D Gaussian Splatting（3DGS）生成で、入力画像の細かな見た目を保つための表現学習と2D・3D間の対応付けを扱う研究論文。

## 著者の主張

- 著者らは、事前学習済みFLUXの特徴を疎な構造潜在表現（DA-SLAT）として使い、デコーダのみの構成で3DGSへ変換する方法を提案している。また、疎な3D構造を扱うSMDiTと、2D画像トークンを仮想平面に配置するMARoPEを組み合わせ、明示的な幾何キャリブレーションなしで2D・3D特徴を対応付けると説明している。論文記載のベンチマーク実験では、外観関連指標で比較手法を上回ったと著者らは報告している。これらは論文中の手法説明と著者らによる実験結果であり、独立した再測定ではない。

## 裏取り・注意点

- arXivの論文本文と要旨で、手法の構成、実験設定、公開日を確認した。生成実験では疎ボクセル配置が与えられる前提で、条件付けに1資産あたり24枚の1024解像度画像をレンダリングし、50サンプリングステップを使い、8基のNVIDIA A100で実験したと記載されている。したがって、論文の評価条件をそのまま一般利用者向けの実行手順とみなすことはできない。配布物の実行や独立した再現確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（v2、2026-12-18改訂）: https://arxiv.org/abs/2606.24874
本文HTML: https://arxiv.org/html/2606.24874v2

## 変更履歴

- 2026-12-22: 初回登録

---
name: "Flow-Induced Diagonal Gaussian Processes"
genre: "article"
url: "https://arxiv.org/abs/2509.17153"
published: "2025-09-21"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138474457131790793"]
fetched_at: "2026-12-31T04:31:36.916737+00:00"
---

# Flow-Induced Diagonal Gaussian Processes

## テーマ

- ニューラルネットワークの重みの不確実性を、コンパクトな inducing weight matrix で低次元部分空間へ射影する Flow-Induced Diagonal Gaussian Processes（FiD-GP）を扱う論文。

## 著者の主張

- 著者らは、normalising-flow priors と spectral regularisations を使い、特徴勾配の幾何に合わせて inducing subspace を調整する手法を提示しています。また、Out-of-Distribution（OoD）検出向けに single-pass projection を設計できると述べています。要旨では、回帰、画像分類、semantic segmentation、OoD検出の実験で、SVGP系ベースラインより不確実性推定を改善し、パラメータを約51%、モデルサイズを約75%圧縮したと報告しています。これらは論文著者による主張です。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、要旨、投稿履歴を確認しました。要旨には推論計算量が inducing weights の数に依存して増えるという制約も記載されています。数値や性能は著者らの論文内評価として記載されており、独立した再現・実測は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2509.17153

## 変更履歴

- 2026-12-31: 初回登録

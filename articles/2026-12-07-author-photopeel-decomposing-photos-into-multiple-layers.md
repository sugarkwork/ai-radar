---
name: "PhotoPeel: Decomposing Photos into Multiple Layers"
genre: "image-gen"
url: "https://arxiv.org/abs/2612.11925"
published: "2026-12-07"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2133452681427705928"]
fetched_at: "2026-12-25T08:18:33.957537+00:00"
---

# PhotoPeel: Decomposing Photos into Multiple Layers

## テーマ

- 写真と各対象のマスクを入力し、透明度付きの前景レイヤーと補完済み背景を同時に生成する画像分解手法。分離した素材を移動・再配置する編集用途に関係する研究。

## 著者の主張

- 著者らは既存のRGB-VAEを固定し、アルファマットをグレースケール画像として別に符号化・復号する方式を提案している。学習用に17万場面、39万6000のRGBA前景を含む合成データセットPhotoPeel-170kを構築し、実画像ベンチマークで分解性能を評価したと報告している。

## 裏取り・注意点

- arXivの要旨で、マスクを必要とする入力条件、背景補完と複数RGBA前景の同時生成、RGB-VAEの固定を確認した。性能は著者による評価であり、独立実測ではない。論文の要旨ページでは利用可能な実装や重みの配布条件を確認できない。投稿の時刻は上海時間で、arXivの初版提出日時はUTCの2026年12月7日19:01。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Mridul Khurana、Anirudth Nambirajan、Philippe Bouttefroy。arXiv論文要旨・提出履歴 https://arxiv.org/abs/2612.11925

## 変更履歴

- 2026-12-25: 初回登録

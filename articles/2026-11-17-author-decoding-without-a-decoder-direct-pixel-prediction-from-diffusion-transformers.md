---
name: "Decoding Without a Decoder: Direct Pixel Prediction from Diffusion Transformers"
genre: "article"
url: "https://hanshengchen.com/dwd/"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/toyxyz3/status/2123478096171143662"]
fetched_at: "2026-12-25T04:42:41.273390+00:00"
---

# Decoding Without a Decoder: Direct Pixel Prediction from Diffusion Transformers

## テーマ

- DWDはDiTの最終層に線形の画素予測ヘッドを追加し、サンプリング最終ステップで画素パッチを直接出力する手法。既存のノイズ除去ヘッドはサンプリングに残す。

## 著者の主張

- 著者は末尾のTransformerブロックとヘッドを微調整し、画素ヘッドにL1・LPIPS・敵対的損失、ノイズ除去ヘッドに元モデルを基準としたL2損失を用いると説明。Wan2.1 14Bのワーピング誤差は1.52から1.18（×10⁻³）へ低下し、AnisoFlow-H/16のImageNet FIDは1.55から1.43になったと報告している。

## 裏取り・注意点

- 公式プロジェクトページの手法説明と評価表、リンク先の論文書誌を確認。数値は著者の実験報告。FLUX.2 kleinの4ステップ版ではFIDが21.50から21.92となり、全指標の改善を示すものではない。コードのリンクはページ上で「coming soon」と表示されている。unverified：実用性・再現性は独立確認していない。公開日はリンク先論文の初回投稿日を採用。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者のプロジェクトページ https://hanshengchen.com/dwd/ 。論文書誌・投稿履歴 https://arxiv.org/abs/2611.22287 。

## 変更履歴

- 2026-12-25: 初回登録

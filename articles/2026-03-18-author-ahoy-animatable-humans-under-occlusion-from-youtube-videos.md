---
name: "AHOY! Animatable Humans under Occlusion from YouTube Videos"
genre: "3d-motion"
url: "https://miraymen.github.io/ahoy/"
published: "2026-03-18"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2135405006010695707"]
fetched_at: "2026-12-23T07:37:10.198126+00:00"
---

# AHOY! Animatable Humans under Occlusion from YouTube Videos

## テーマ

- 家具などで身体の一部が隠れた単眼動画から、任意の姿勢で動かせる3D Gaussian Splattingアバターを再構築する研究。公式ページでは入力動画、標準姿勢の再構築結果、別の動作を与えた結果を比較できる。

## 著者の主張

- 著者らは、人物に合わせて調整した拡散モデルで未観測の身体領域の教師動画を生成し、標準姿勢から姿勢依存のGaussian表現を学習する方法を提案している。生成された複数視点間の不整合を扱うためにマップ用と変形用の姿勢を分離し、頭部と身体を分けて顔の同一性を保持するという。遮蔽の多いYouTube動画と多視点撮影データで評価し、新しい姿勢への動作付与やスマートフォン動画から再構築した3Dシーンへの配置を示している。

## 裏取り・注意点

- unverified。公式ページと著者論文で手法の概要、評価対象、比較デモの説明を確認した。品質の優位性は著者による報告であり、独立実測は未確認。遮蔽された領域は生成モデルによる補完を含むため、実際の形状や衣服と一致する保証はない。実用性と再現性は未確認。公開日はリンク先論文のarXiv初回投稿日を採用した。公式プロジェクトページ自体の公開日は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者公式プロジェクトページ：https://miraymen.github.io/ahoy/
著者論文・初回投稿履歴：https://arxiv.org/abs/2603.17975

## 変更履歴

- 2026-12-23: 初回登録

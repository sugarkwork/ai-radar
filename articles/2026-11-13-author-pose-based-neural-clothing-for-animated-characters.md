---
name: "Pose-based Neural Clothing for Animated Characters"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.18253"
published: "2026-11-13"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123521701879402851"]
fetched_at: "2026-12-25T05:30:34.595647+00:00"
---

# Pose-based Neural Clothing for Animated Characters

## テーマ

- キャラクターのポーズから衣服の変形を推定するニューラル手法。単一キャラクターの単一衣服を対象に、ポージング中の折り目や細かいしわのプレビューを目指す。

## 著者の主張

- Disney Research Studios、ETH Zürich、Pixarの研究者らは、シミュレーション結果でメッシュVAEを事前学習し、入力形状を段階的に平滑化した後、関節ポーズと身体表面変位を使う予測器へ移行する手法を提案。線形ブレンドスキニングの重みで身体の変位を衣服メッシュに対応付け、局所法線分布の損失で細かいしわの平滑化を抑える。著者らは制作素材と公開データセットで対話的な推論速度としわの再現を報告している。

## 裏取り・注意点

- unverified。論文に手法と著者による評価を確認。実用・再現性は独立に未確認。準静的なフレーム単位の予測であり、着地後の揺れなど過去の運動に由来する慣性は直接扱わない。Blender用アドオンとしての動作は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Heidenreichほか、arXiv v1、2026-11-13。概要・公開日 https://arxiv.org/abs/2611.18253 本文の手法§3・評価§4 https://arxiv.org/html/2611.18253v1

## 変更履歴

- 2026-12-25: 初回登録

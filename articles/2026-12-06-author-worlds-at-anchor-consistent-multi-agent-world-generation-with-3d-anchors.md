---
name: "Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors"
genre: "article"
url: "https://arxiv.org/abs/2612.09618"
published: "2026-12-06"
flags: ["unverified"]
risk_notes: "性能値と有効性は論文著者による報告であり、独立実測として確認したものではありません。実用・再現性も未確認です。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131305487618523201"]
fetched_at: "2026-12-27T18:58:53.302609+00:00"
---

# Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors

## テーマ

- 複数のエージェントが同じ環境を移動するとき、それぞれの視点から生成される動画のシーン整合性を保つためのマルチエージェント動画ワールドモデル。

## 著者の主張

- 著者らは、共有3Dアンカーを介して各視点の動画トークン間で情報を交換する「3D Anchor Attention」を提案。カメラレイに沿ってアンカーを配置し、初期画像で見えていない領域のアンカー深度を生成中に調整して、同じシーン位置に対応する視点間の情報共有を促すと説明している。論文ではSharedScene-Benchを導入し、静的・動的シーンで既存手法よりシーン整合性が高かったと報告。

## 裏取り・注意点

- 論文ページと著者のプロジェクトページで、手法の概要および評価設定の説明を確認。プロジェクトページには、生成動画をカメラ姿勢なしでDepth Anything 3により共同再構成する可視化と、アンカー深度の精緻化を追うビューアが掲載されている。比較は著者らの報告であり、独立評価ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2612.09618
著者プロジェクトページ: https://kowoonho.github.io/Worlds-at-Anchor/

## 変更履歴

- 2026-12-27: 初回登録

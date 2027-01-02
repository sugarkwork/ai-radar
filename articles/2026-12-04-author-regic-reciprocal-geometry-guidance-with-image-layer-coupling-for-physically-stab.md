---
name: "ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction"
genre: "article"
url: "https://arxiv.org/abs/2612.07983"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "論文中の数値と効果は著者らの報告であり、独立実測ではない。コードの公開状況や実環境での再現性はこの資料から確認できない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130180577693417782"]
fetched_at: "2027-01-02T03:57:29.688238+00:00"
---

# ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction

## テーマ

- 単一画像から、隠れた部分を含む物体形状と周囲の背景形状を再構成し、物体とシーンの幾何整合性や物理シミュレーション時の安定性を扱う研究。

## 著者の主張

- 著者らは、事前学習済みの3D物体生成モデルと単眼幾何推定モデルを追加学習なしで組み合わせるReGICを提案。物体相対深度を使ったシーン形状の更新と、更新後の形状に基づく物体再生成を反復するほか、遮蔽状態の異なる同一視点画像間で対応トークンを結び付け、表面の整合性を高める手法を説明している。論文の報告では、80件の3D-FRONTシーンでsource-view IoU 97.31%、安定性84.48%。これらは著者らの実験結果。

## 裏取り・注意点

- arXivの論文ページで著者、概要、提出日を確認。概要に記載された手法と数値は投稿文と一致する。コードや実装の公開、第三者による再現結果、実環境での再現性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.07983

## 変更履歴

- 2027-01-02: 初回登録

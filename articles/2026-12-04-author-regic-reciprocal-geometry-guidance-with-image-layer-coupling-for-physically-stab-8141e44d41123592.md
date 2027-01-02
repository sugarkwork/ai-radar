---
name: "ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction"
genre: "article"
url: "https://stevejaehyeok.github.io/ReGIC_page/"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "コードは未公開と公式リポジトリに記載。97.31%のsource-view IoUと84.48%のstabilityは著者らが80件の3D-FRONTシーンで報告した値で、独立実測ではない。実装の利用可能性・再現性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130180577693417782"]
fetched_at: "2027-01-02T03:57:27.289314+00:00"
---

# ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction

## テーマ

- 単一画像から、見えていない物体部分も補完した、物体ごとに編集可能な3Dシーンを再構成する研究。物体形状と床などの周囲形状の食い違いを抑え、シミュレーション後の安定性も評価する。

## 著者の主張

- 著者らは、追加学習なしで事前学習済みの3D物体生成モデルと単眼ジオメトリ推定モデルを組み合わせるReGICを提案。物体相対深度でシーン形状を精緻化し、その形状を物体の再生成に反映するRGG、遮蔽状態の異なる同一視点画像間で対応領域の情報を共有するTRIC、生成器のカメラに合わせるホモグラフィ補正と適応的フレーミングを説明している。80件の3D-FRONTシーンでsource-view IoU 97.31%、1秒後のstability 84.48%を報告。これらは著者らの評価結果。

## 裏取り・注意点

- プロジェクトページとarXiv論文で著者、手法の概要、評価値を確認。公式GitHub READMEはコードが未公開と明記している。したがって、記事にある手順・手法説明は一次資料に基づくナレッジ情報として扱い、コードを用いた実用性や再現性、報告値の独立検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者プロジェクトページ: https://stevejaehyeok.github.io/ReGIC_page/ ／ 論文と公開日: https://arxiv.org/abs/2612.07983 ／ 著者らの公式リポジトリ: https://github.com/stevejaehyeok/ReGIC

## 変更履歴

- 2027-01-02: 初回登録

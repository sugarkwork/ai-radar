---
name: "One-shot Compositional 3D Head Avatars with Deformable Hair (CompHairHead)"
genre: "3d-motion"
url: "https://yuansun-xjtu.github.io/CompHairHead.io/"
published: "2026-04-16"
flags: ["unverified"]
risk_notes: "ページおよび論文が述べる手法・定性的な効果は、独立した実機評価や再現性確認を意味しない。実用性・再現性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138976034003534047"]
fetched_at: "2027-01-02T08:25:04.203452+00:00"
---

# One-shot Compositional 3D Head Avatars with Deformable Hair (CompHairHead)

## テーマ

- 単一の正面ポートレートから、顔と髪を分離して再構成し、それぞれ異なる方式で変形させる3D頭部アバター手法。

## 著者の主張

- 著者らは、元画像と髪を除去した画像をそれぞれ3D Gaussian Splatting（3DGS）表現にし、髪のない頭部をFLAMEメッシュへ非剛体登録して表情変形に追従させると説明している。髪は意味ラベルと境界を考慮した再割り当てで分離し、ケージ構造とPosition-Based Dynamics（PBD）で頭部の動き、重力、慣性に応じて変形させる。著者らは、髪型転送や多様な頭部動作・表情でのアニメーションを示し、髪の動きと顔の細部保持が改善すると報告している。

## 裏取り・注意点

- プロジェクトページとarXivの論文要旨で、顔と髪を別々に3DGS化する構成、FLAMEへの登録、意味ラベルと境界を使った髪の分離、ケージを用いたPBDの説明を確認。改善・リアルさに関する評価は著者らの記述であり、独立実測ではない。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者らのプロジェクトページ: https://yuansun-xjtu.github.io/CompHairHead.io/
arXiv論文ページ: https://arxiv.org/abs/2604.14782

## 変更履歴

- 2027-01-02: 初回登録

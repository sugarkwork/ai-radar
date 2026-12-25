---
name: "SViM3D: Stable Video Material Diffusion for Single Image 3D Generation"
genre: "article"
url: "https://openaccess.thecvf.com/content/ICCV2025/html/Engelhardt_SViM3D_Stable_Video_Material_Diffusion_for_Single_Image_3D_Generation_ICCV_2025_paper.html"
published: "2025-10-09"
flags: ["unverified"]
risk_notes: "指定のCVF HTML URLは取得できなかった。著者の公式プロジェクトページとarXivで内容を確認した。公開日はarXiv初版の投稿日。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133381673932788086"]
fetched_at: "2026-12-25T07:53:38.501159+00:00"
---

# SViM3D: Stable Video Material Diffusion for Single Image 3D Generation

## テーマ

- 単一画像とカメラ軌道から、複数視点のRGB画像、PBR材質パラメータ、表面法線を同時に推定する研究。材質編集や再照明、3D素材の再構築を扱う。

## 著者の主張

- 著者はSV3Dを改変して材質と法線を同時生成する。再構築では照明表現を先に最適化し、修正版Instant-NGPを最適化した後、DMTetで形状を精緻化する。最後にメッシュを抽出し、xatlasでUV展開してテクスチャをベイクする。著者は複数の物体中心データセットで再照明と新規視点生成の性能を評価している。

## 裏取り・注意点

- 著者の公式ページで生成と再構築の工程を確認した。論文は物体中心画像を対象とする。性能評価は著者による報告で、独立実測は未確認。Blender専用アドオンとしての対応や配布条件は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者公式プロジェクト https://svim3d.aengelhardt.com/ 、論文著者によるarXiv掲載 https://arxiv.org/abs/2510.08271

## 変更履歴

- 2026-12-25: 初回登録

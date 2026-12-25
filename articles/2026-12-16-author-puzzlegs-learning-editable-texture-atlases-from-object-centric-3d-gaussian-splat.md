---
name: "PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting"
genre: "article"
url: "https://arxiv.org/abs/2612.26152"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133593218751013372"]
fetched_at: "2026-12-25T02:15:20.475746+00:00"
---

# PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting

## テーマ

- 写真から再構成した3D Gaussian Splattingに、画像編集ソフトで変更できる共通の2Dテクスチャアトラスを導入する研究。既存の再構成形状を固定し、3D表面とUV座標の双方向写像を学習する。

## 著者の主張

- 著者らは、共有アルベド、各サーフェルの陰影、視点依存の球面調和関数残差を分離し、学習後はアトラスの差し替えや描画によって再学習なしで外観を編集できると報告。公式デモでは仏像の腹にオレンジ色の花を描く例を紹介している。DTUの10シーンにおけるUV重複率はPuzzleGS 1.77%、Texture-GS 6.96%。一方、アトラス占有率は52.51%と85.57%で、PuzzleGSのほうが低い。

## 裏取り・注意点

- 論文と著者のプロジェクトページで手法・評価値を照合。unverified。実用性・再現性は独立に未確認。著者によると穴や複雑な位相ではUVの重複や伸びが生じ、残差層に保存された細部は差し替え後も元の色を保持する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文：https://arxiv.org/abs/2612.26152
著者のプロジェクトページ：https://chengkunli96.github.io/PuzzleGS/

## 変更履歴

- 2026-12-25: 初回登録

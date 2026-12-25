---
name: "DreamBooth3D: Subject-Driven Text-to-3D Generation"
genre: "3d-motion"
url: "https://dreambooth3d.github.io/"
published: "2023-03-23"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2136220375776469435"]
fetched_at: "2026-12-25T01:12:03.350653+00:00"
---

# DreamBooth3D: Subject-Driven Text-to-3D Generation

## テーマ

- DreamBooth3Dは、対象の写真3〜6枚とテキストプロンプトを入力し、対象に対応したNeRFの体積表現を生成する研究手法。公式ページは木製のフクロウなどの作例とメッシュ抽出例を掲載している。

## 著者の主張

- 著者は、部分学習したDreamBoothで初期NeRFを最適化し、そこから複数視点をレンダリングして完全学習したDreamBoothで画像を変換する。得られた擬似多視点画像でモデルを追加学習し、SDS損失と多視点再構成損失を使って最終NeRFを最適化する。材質・色・姿勢などの変更例も示している。

## 裏取り・注意点

- 公式ページの手法説明とメッシュ抽出の記述を確認した。Marching Cubesで体積表現からメッシュを抽出できると著者は説明する。実用性・再現性は未確認。ページには実行用コードや学習済み重みへの配布リンクは確認できない。写真に写らない面の形状精度は作例だけでは保証できない。公開日はリンク先論文のarXiv初回投稿日。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者公式ページ https://dreambooth3d.github.io/ （Approach、Material Change、Mesh extraction）
arXiv https://arxiv.org/abs/2303.13508 （初回投稿日・論文概要）

## 変更履歴

- 2026-12-25: 初回登録

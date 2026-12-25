---
name: "Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.24835"
published: "2026-12-15"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133396785687343459"]
fetched_at: "2026-12-25T08:53:37.135729+00:00"
---

# Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video

## テーマ

- DexGEM Labなどの研究者による、一人称動画から左右の手の3D姿勢、実尺度の頭部カメラ軌跡、手ごとの時刻付き動作記述を推定する研究。単眼または同期ステレオRGB動画を対象とする。

## 著者の主張

- 著者らは凍結したCosmos 3をパラメータ効率のよい方法で適応させ、生成側でカメラ内部パラメータを条件として手とカメラの連続座標を回帰し、理解側で左右別の動作タイムラインを生成すると説明している。ARCTIC、HOT3D、EgoStandardの手フレーム精度はそれぞれ1.000、0.992、1.000と報告。16秒の動画を単一GPUで6.7秒で処理したとする。

## 裏取り・注意点

- unverified。一次論文の要旨で手法と報告値を確認した。評価値は著者による測定であり、独立した実測や実用環境での再現性は未確認。カメラ軌跡の並進誤差として報告された14.4 mmと13.3 mmは、軽量KLTバンドル調整を用いた結果。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXivの論文ページに著者、要旨、v1の提出日が掲載されている。https://arxiv.org/abs/2612.24835

## 変更履歴

- 2026-12-25: 初回登録

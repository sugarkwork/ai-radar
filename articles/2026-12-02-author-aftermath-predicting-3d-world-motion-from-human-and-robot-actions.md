---
name: "AfterMath: Predicting 3D World Motion from Human and Robot Actions"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.04328"
published: "2026-12-02"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2130369319984845116"]
fetched_at: "2026-12-29T01:54:07.433570+00:00"
---

# AfterMath: Predicting 3D World Motion from Human and Robot Actions

## テーマ

- 人またはロボットの予定動作を条件として、シーン内の3D点がどう動くかを予測するAfterMathを扱う研究論文。Blender用の素材や3D形状モデルの配布ではなく、3D動作予測手法についての資料。

## 著者の主張

- 論文によると、入力は初期画像、その3D pointmap、および人またはロボットの予定動作列で、出力はシーン内の点の軌跡。事前学習済み動画拡散バックボーンを反復デノイズなしの単一forward passで使い、点の変位・速度・加速度を同時に予測する。人の手とロボットアームの動作を3D表面形状で表現し、人のインタラクション動画と5種類のロボット実施形態のデータで評価したと記載。著者らはRTX PRO 6000 Blackwell 1台で21フレームを1秒、ピークGPUメモリ8.7 GB、OOD人間評価のDQSで比較手法より53.3%改善と報告。また、物体を持たずに行った人のジェスチャーから予測した物体軌跡を用い、実環境の5つの操作タスクでロボット実行を誘導したと報告している。これらは論文中の著者報告であり、独立実測ではない。

## 裏取り・注意点

- 論文要旨とarXivの投稿情報を確認。論文ページには2026-12-02の投稿日が表示されている。性能値・タスク数は論文の記載を確認したもので、こちらでモデルの実行や実験再現はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文「AfterMath: Predicting 3D World Motion from Human and Robot Actions」: https://arxiv.org/abs/2612.04328

## 変更履歴

- 2026-12-29: 初回登録

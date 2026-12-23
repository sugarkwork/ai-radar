---
name: "MetHoR: Metric Hand Motion Reconstruction from Egocentric Videos"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.28413"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "著者の報告値。独立再現は未確認。短い軌跡や手の大きさによる尺度の曖昧さがあり、長期ドリフトの評価は限定的。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133993199756857636"]
fetched_at: "2026-12-23T09:31:42.270642+00:00"
---

# MetHoR: Metric Hand Motion Reconstruction from Egocentric Videos

## テーマ

- 手が画面外に出る際、可視領域の縮小を奥行きの変化と誤認する Box Illusion を抑え、手の世界座標系での軌跡を復元する手法。

## 著者の主張

- TwinBox は可視部分の枠と全関節を囲む枠から得た二つの画像に同じ完全な3D手形状を教師信号として与える。推論時は各観測フレームで一つのクロップを使う。CaliFlow は切断度に応じた相関誤差と欠測を学習時に模擬し、軌跡の補正と欠測区間の補間を行う。著者は未見の H2O の正解右手軌跡で世界座標関節誤差が HaWoR の37.4 mmから15.7 mmになったと報告する。

## 裏取り・注意点

- 論文本文で TwinBox、CaliFlow、カメラ姿勢による世界座標への変換と評価手順を確認。H2O の比較は正解軌跡を共有した条件であり、検出からの総合性能を示す値ではない。著者の実験結果であり、独立実測は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Yiqing Wang ほか、arXiv:2612.28413v1、2026-12-17。https://arxiv.org/abs/2612.28413 本文 https://arxiv.org/html/2612.28413v1 第3節・第4節。

## 変更履歴

- 2026-12-23: 初回登録

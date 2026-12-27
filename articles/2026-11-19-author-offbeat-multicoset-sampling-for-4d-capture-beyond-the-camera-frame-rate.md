---
name: "OffBeat: Multicoset Sampling for 4D Capture Beyond the Camera Frame Rate"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.26347"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2124510717202100502"]
fetched_at: "2026-12-27T03:42:45.925646+00:00"
---

# OffBeat: Multicoset Sampling for 4D Capture Beyond the Camera Frame Rate

## テーマ

- マルチカメラの総フレーム数を増やさず、カメラごとの撮影時刻をずらして動きの異なる時点を捉える4D再構成手法 OffBeat。

## 著者の主張

- 論文は、キャリブレーション情報から同時撮影するカメラ群と発火順を導出し、カメラ群ごとの空間的な偏りが新規視点でのちらつきにつながる問題に対して、プリミティブの時間方向の不透明度を各群で均等に重み付けする寿命条件を示す。Spacetime Gaussiansでは最小寿命制約で近似し、平滑化した箱形時間関数で条件を満たすと説明している。著者らのシミュレーションでは、N3DVの動的領域PSNRが4DSloMo全パイプライン比で平均3.04 dB高く、PanopticSportsでは同期撮影と補間にPSNRで comparable と報告されている。これらは論文内の実験報告であり、独立した再現確認ではない。

## 裏取り・注意点

- arXiv掲載の論文要旨と書誌情報を確認。論文は具体的な撮影スケジュール設計と時間方向の重み付け条件を示すため、技術知見として掲載。unverified。実用環境での効果・再現性は未確認であり、数値は著者らのシミュレーション条件における報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [論文・要旨・書誌情報](https://arxiv.org/abs/2611.26347)

## 変更履歴

- 2026-12-27: 初回登録

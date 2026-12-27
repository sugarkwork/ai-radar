---
name: "CADENCE: Temporally Coherent Whole-Body Human Mesh Recovery that Preserves Expressive Hand Motion"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.26783"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2124759856133575100"]
fetched_at: "2026-12-27T08:59:28.596245+00:00"
---

# CADENCE: Temporally Coherent Whole-Body Human Mesh Recovery that Preserves Expressive Hand Motion

## テーマ

- 単眼動画から身体・手・顔を含むSMPL-X推定を行い、全身の揺れを抑えながら手指の速い動きを保つことを目指すCADENCEの手法と評価。

## 著者の主張

- 著者らは、共有C-RADIOv4エンコーダーを使うフレーム単位の推定器と、高解像度の手クロップを使う手指推定経路に、オフラインの時間リファイナーを組み合わせると説明している。リファイナーは運動学的な関節構造と時間方向の注意機構を使い、各関節・各フレームで学習済みゼロ位相フィルターの混合比を選ぶ。論文の評価では、3DPWの加速度誤差が17.4から5.4 mm/s²に低下し、SignAvatars/How2Signの手速度ピーク振幅比は0.98（再学習したSmoothNetは0.35）だったと報告している。これらは論文中の評価条件における著者らの報告値。

## 裏取り・注意点

- arXiv掲載の論文要旨・本文で、モデル構成、適応的な平滑化の説明、評価データセットと投稿文にある数値を確認した。ここで確認したのは論文の記述であり、独立実測やBlenderへのリターゲット結果ではない。論文はポーズ復元を扱い、ゲーム用リグへのリターゲットや接地判定は別工程。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文（本文・公開情報）](https://arxiv.org/abs/2611.26783)

## 変更履歴

- 2026-12-27: 初回登録

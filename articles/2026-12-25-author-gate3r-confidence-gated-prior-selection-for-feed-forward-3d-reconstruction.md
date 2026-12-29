---
name: "Gate3R: Confidence-Gated Prior Selection for Feed-Forward 3D Reconstruction"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.41763"
published: "2026-12-25"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2137866815560708164"]
fetched_at: "2026-12-29T13:46:30.004361+00:00"
---

# Gate3R: Confidence-Gated Prior Selection for Feed-Forward 3D Reconstruction

## テーマ

- 画像からのフィードフォワード3D再構成で、深度やカメラ姿勢などの幾何事前情報を使うかどうかを、推論時の信頼度から選ぶ手法を提案した論文。

## 著者の主張

- 事前情報あり・なしの両経路で再構成し、シーン全体の信頼度を比較する。画像のみの信頼度が事前情報ありの信頼度を閾値より大きく上回る場合は画像のみの結果を選び、それ以外は事前情報ありの結果を採用する。著者らは追加学習不要で、計算量は単一路径の1.67倍と報告している。ScanNet++の評価では、合成された事前情報の劣化条件で画像のみの基準に対し深度相対誤差が11.0%低下し、COLMAPの姿勢を使う17シーンでは1.4%低下したと報告している。

## 裏取り・注意点

- 論文の実験は屋内のScanNet++シーンで、各シーン8視点、MapAnythingとPow3Rを用いている。著者らは有益な事前情報も棄却して改善を取り逃す例を報告している。評価結果は著者の報告であり、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者による論文本文: https://arxiv.org/html/2612.41763v1 。公開日と概要: https://arxiv.org/abs/2612.41763

## 変更履歴

- 2026-12-29: 初回登録

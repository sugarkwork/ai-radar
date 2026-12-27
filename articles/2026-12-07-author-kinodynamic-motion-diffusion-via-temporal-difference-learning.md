---
name: "Kinodynamic Motion Diffusion via Temporal-Difference Learning"
genre: "3d-motion"
url: "https://robfiras.github.io/kinodynamic-motion-diffusion/"
published: "2026-12-07"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2131567553155911932"]
fetched_at: "2026-12-27T12:59:28.669411+00:00"
---

# Kinodynamic Motion Diffusion via Temporal-Difference Learning

## テーマ

- 時間差学習（TD）で短時間幅のモーション拡散モデルを誘導し、ロボットの実行可能性を考慮した長期目標への移動計画を扱う研究。

## 著者の主張

- 著者らは、凍結したモーション拡散モデルF²OMOを、全身トラッカーとロボット物理を含む遷移系として扱い、TD学習した価値関数で方策とRolling Value Guidance（RVG）を誘導すると説明している。記載された評価では、シミュレーション上のUnitree G1が平地の目標に到達し、家具のある部屋で障害物を避け、実機にも転移したと報告している。これらは著者らによる報告であり、独立した再現確認ではない。

## 裏取り・注意点

- 論文の手法説明では、F²OMOが50 Hzの動作を1秒分の窓で扱い、計画ステップごとに10フレームを出力する。価値関数は観測要求を選ぶ方策を介してモデルを誘導し、RVGはノイズを含むフレームに価値関数の勾配を適用する。プロジェクトページは取得できなかったため、著者らのarXiv論文を一次資料として確認した。論文の成功率や速度比較は記載された実験条件での著者報告であり、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- プロジェクトページ: https://robfiras.github.io/kinodynamic-motion-diffusion/ 。著者らの論文・公開日確認: https://arxiv.org/abs/2612.12040

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding"
genre: "article"
url: "https://arxiv.org/abs/2612.04349"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "数値は著者らが記載した評価結果で、独立実測ではない。公式リポジトリでは学習・推論コードとチェックポイントを準備中としており、公開下書きの説明どおり利用できる実装は確認できない。実用上の再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132475715580838012"]
fetched_at: "2026-12-26T15:55:39.407119+00:00"
---

# Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding

## テーマ

- 動画中の3D運動・空間関係を質問応答する際、軌跡をどの対象の、どの基準座標で表すかを扱うQuartet4Dの研究論文。

## 著者の主張

- 著者らは、質問文から追跡対象と必要な基準位置・向きを特定し、外部の幾何モデルで得た対象の3D軌跡をその基準座標で表現して、元動画・質問とともに回答モデルへ渡す構成を示す。公式ページはBEDLAM2-Valの制御実験で、同一のground-truth軌跡について、世界座標と基準情報を入力した場合の77.9%に対し、質問座標系で軌跡を表した場合は87.1%と報告する。またDSI-BenchではQwen3.5-9B構成についてsample-wise 63.3%、group-wise 51.9%と報告する。これらは著者らの報告値。

## 裏取り・注意点

- 論文本文と公式プロジェクトページで、対象・視点のgrounding、相対軌跡の構築、軌跡を動画・質問と組み合わせたQAという流れ、および上記の評価値を確認した。公式GitHub READMEは学習・推論コードとHugging Faceチェックポイントを「準備中」と記載しているため、現時点で一般利用できる実装やチェックポイントは確認できない。実機での再現性・実用性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2612.04349
公式プロジェクトページ: https://cvlab-kaist.github.io/Quartet4D/
公式リポジトリREADME: https://github.com/cvlab-kaist/Quartet4D

## 変更履歴

- 2026-12-26: 初回登録

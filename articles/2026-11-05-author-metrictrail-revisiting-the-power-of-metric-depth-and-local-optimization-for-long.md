---
name: "MetricTrail: Revisiting the Power of Metric Depth and Local Optimization for Long-Sequence Streaming 3D Reconstruction"
genre: "article"
url: "https://research.nvidia.com/labs/sil/projects/metrictrail/"
published: "2026-11-05"
flags: ["unverified"]
risk_notes: "評価結果は著者らが論文で報告したもので、独立した再現確認ではない。"
type: "article"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/tokufxug/status/2121790225467007453"]
fetched_at: "2026-12-17T03:04:23.077874+00:00"
---

# MetricTrail: Revisiting the Power of Metric Depth and Local Optimization for Long-Sequence Streaming 3D Reconstruction

## テーマ

- 長い単眼RGB動画からカメラの動きと密な3D形状を推定するストリーミング再構成手法。

## 著者の主張

- 著者らは、DPVOの疎な局所推定に単一画像のメトリック深度をパッチ深度の初期値および最適化中のソフト制約として加え、凍結したDINOv3表現を学習済みアダプター経由で対応点推定に利用すると説明する。対応推定器とアダプターは短い動画クリップで学習し、長系列用の追加学習データや最適化窓の拡張は不要としている。論文では、指定されたRGB評価条件のKITTI、Oxford Spires、VBRで比較対象中の平均軌跡誤差が最小だったと報告。これは著者らの評価報告である。

## 裏取り・注意点

- 手法の概要と評価は公式プロジェクトページおよび論文で確認できる。KITTI-02の12.70 FPS、ピークGPUメモリ3.21 GBという報告は、カメラ内部パラメーターを与えた条件。性能はデータセット・評価条件に依存し、独立した再現結果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページと論文PDF。公開日はarXivの論文記録で確認。

## 変更履歴

- 2026-12-17: 初回登録

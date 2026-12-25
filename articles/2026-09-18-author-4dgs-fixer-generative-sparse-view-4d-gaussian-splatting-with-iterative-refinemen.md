---
name: "4DGS-Fixer: Generative Sparse-View 4D Gaussian Splatting with Iterative Refinement Guided by Video Diffusion Priors"
genre: "3d-motion"
url: "https://arxiv.org/abs/2609.21176"
published: "2026-09-18"
flags: ["unverified"]
risk_notes: "論文の手法・評価値は著者らの報告であり、独立した再現確認はしていない。著者らは精緻化段階の計算コストが高く、生成結果の不完全さの影響を受ける可能性も記載している。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133245776188879291"]
fetched_at: "2026-12-25T20:12:10.428791+00:00"
---

# 4DGS-Fixer: Generative Sparse-View 4D Gaussian Splatting with Iterative Refinement Guided by Video Diffusion Priors

## テーマ

- 疎な4視点動画から動的シーンを再構成する4D Gaussian Splatting（4DGS）の手法。

## 著者の主張

- 著者らは、各時刻の4視点画像からMVSAnywhereで深度を推定し、深度マップを融合した密なカラー点群で4DGSを初期化する手順を記載。その後、実カメラ間の補間軌道に沿って新規視点動画をレンダリングし、両端の観測画像とともに事前学習済みCogVideoV2Vへ入力して復元する。復元動画を疑似教師信号としてキャッシュし、更新した4DGSに合わせて定期的に更新しながら最適化する。Neural3DVの6シーンを用い、4視点を学習用、残りをテスト用として比較した著者らの評価では、PSNR 24.18 dB、LPIPS 0.128を報告。比較対象4C4DはPSNR 22.29 dB、LPIPS 0.146。

## 裏取り・注意点

- arXiv掲載の論文本文で手順、評価設定、数値、制約を確認。これは著者らの評価報告で、独立実測や再現確認を示すものではない。論文は精緻化段階の計算コストが高く、生成の不完全さに影響される可能性を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文（手法・評価・制約）: https://arxiv.org/html/2609.21176v4
arXiv書誌情報（公開日）: https://arxiv.org/abs/2609.21176

## 変更履歴

- 2026-12-25: 初回登録

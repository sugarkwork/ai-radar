---
name: "PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.11717"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "論文著者による実験報告であり、独立した再現確認はない。評価条件はDNA-Renderingの動的領域、入力8視点・512×512解像度。論文は入力解像度への依存と未知シーンへの汎化を制約として挙げている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130686409262485794"]
fetched_at: "2026-12-28T09:50:41.156210+00:00"
---

# PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction

## テーマ

- PointSplatV2は、同期した疎視点動画から連続的な4D Gaussian表現をフィードフォワードで再構成する手法。論文では、入力フレーム・視点の特徴を潜在場にまとめ、幾何情報に基づく時空間クエリが複数の観測特徴を集めてGaussianを予測する構成を説明している。長い動画向けに、連続チャンクの重複区間でレンダリングの整合性を学習するBASTも提案している。

## 著者の主張

- 著者らは、個々の視点や時刻ごとに独立したGaussianを予測する方式に比べ、共有された連続表現によって時間方向のちらつきや冗長なプリミティブを抑え、低遅延で品質とコンパクトさを改善すると報告している。DNA-Renderingの動的領域評価では、入力8視点・512×512で、PointSplatV2は1チャンクあたり77k Gaussian、1フレームあたり0.23秒と報告。PointSplatは284k、0.43秒であり、単純比ではGaussian数約3.7分の1、時間約1.9分の1。ただしこれは論文に記載された比較結果で、独立実測ではない。

## 裏取り・注意点

- 手法の構成、BASTの重複区間損失、評価条件および数値は論文本文で確認できる。論文は入力解像度への依存と未知シーンへの汎化を課題として挙げている。長系列ではテスト時最適化（TTO）を任意で使う構成も記載されており、その場合は論文表で1フレームあたり11.09秒と報告されている。記載された数値や効果は著者らの実験・説明に基づき、独立した再現性や実用上の性能は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction）。公開日: 2026-12-07。

## 変更履歴

- 2026-12-28: 初回登録

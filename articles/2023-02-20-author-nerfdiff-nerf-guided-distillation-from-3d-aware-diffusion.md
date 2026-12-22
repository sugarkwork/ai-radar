---
name: "NerfDiff: NeRF-guided Distillation from 3D-aware Diffusion"
genre: "article"
url: "https://jiataogu.me/nerfdiff/"
published: "2023-02-20"
flags: ["unverified"]
risk_notes: "未検証。実行可能なコードとデータはプロジェクトページで「coming soon」とされており、実用条件や再現性は確認できていません。論文の性能評価は著者らの報告として扱います。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134952033568375139"]
fetched_at: "2026-12-21T19:45:32.221504+00:00"
---

# NerfDiff: NeRF-guided Distillation from 3D-aware Diffusion

## テーマ

- 単一画像から、入力カメラでは見えない方向のビューを合成するNerfDiffの研究紹介。画像条件付きNeRFと3D-aware conditional diffusion model (CDM) を組み合わせ、複数視点の整合性を保ちながら隠れた領域を推定する方法を扱う。

## 著者の主張

- 著者らの説明では、学習時にカメラ空間のtriplane-based NeRFとCDMを共同学習する。テスト時は入力画像からNeRF表現を初期化し、NeRFのレンダリングを条件にCDMで複数の仮想ビューを生成・改良し、それらでNeRFを微調整する。NeRFと拡散過程を交互に導くNeRF-guided distillationにより、仮想ビュー間の3D整合性を保つ設計としている。著者らはShapeNet、ABO、Clevr3Dで既存手法を上回ったと報告しているが、これは論文中の著者報告であり、独立した実測ではない。

## 裏取り・注意点

- プロジェクトページはICML 2023と記載し、論文リンクとデータセット別の結果動画を掲載している。同ページではコードとデータを「Coming soon」としているため、利用手順や実行条件を確認できず、実用・再現性は未確認。単一画像から見えない形状を補う課題は不確定性を含み、著者らも仮想ビュー生成を通じた推定として説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者のプロジェクトページと、同ページからリンクされた論文。プロジェクトページには概要、手法のパイプライン、データセット別の結果が掲載されている。

## 変更履歴

- 2026-12-22: 初回登録

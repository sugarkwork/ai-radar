---
name: "GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion"
genre: "article"
url: "https://tanushreebanerjee.github.io/geofix/"
published: "2026-12-05"
flags: ["unverified"]
risk_notes: "unverified：記事と論文に示された手法・評価結果について、独立した再現や実機での動作確認は未確認。プロジェクトページではコードは「coming soon」とされている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/tokufxug/status/2130838639227834811"]
fetched_at: "2026-12-28T06:39:20.830392+00:00"
---

# GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion

## テーマ

- 疎な視点から構築した3D Gaussian Splatting（3DGS）のレンダリングに生じる浮遊物、ぼけ、欠落を、複数視点の幾何情報を使って改善するGeoFixの研究紹介。Blender用の3D形状素材ではなく、3D再構成・レンダリングの技術記事。

## 著者の主張

- 著者らの説明では、GeoFixは複数視点の3D再構成タスクで学習した幾何学的基盤モデルの潜在空間でレンダリングを改良し、訓練画像をターゲットカメラへワープした画素整列画像と近傍の訓練画像をガイドに使う。記事掲載の評価では、DL3DVの保留テストセットでPSNR 20.44 dB、比較対象の最良値として挙げた18.13 dBを上回ったと報告している。これらは著者らが記事・論文で述べる手法と評価結果であり、独立実測ではない。

## 裏取り・注意点

- 一次資料のプロジェクトページには手法の概要、ワープの説明、比較データが掲載され、arXiv論文ページでは2026-12-05提出、2026-12-08改訂と確認できる。コードはプロジェクトページで「coming soon」と記載されており、記事から実装を入手して再現する手順や実行環境は確認できない。評価数値と効果は著者らの報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者らのプロジェクトページ: https://tanushreebanerjee.github.io/geofix/\narXiv論文ページ: https://arxiv.org/abs/2612.08438

## 変更履歴

- 2026-12-28: 初回登録

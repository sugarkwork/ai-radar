---
name: "Sculpt3D: Multi-View Consistent Text-to-3D Generation with Sparse 3D Prior"
genre: "article"
url: "https://arxiv.org/abs/2403.09140"
published: "2024-03-14"
flags: ["unverified"]
risk_notes: "論文と著者ページに記載された手法・評価結果であり、この記録では実機動作や再現性を独立に確認していない。76%は著者らによるT3Bench出力の手動一貫性評価。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134310291361992974"]
fetched_at: "2026-12-21T18:06:39.268409+00:00"
---

# Sculpt3D: Multi-View Consistent Text-to-3D Generation with Sparse 3D Prior

## テーマ

- Sculpt3Dは、テキストからの3D生成で起きる形状や見た目の視点間の不整合に対し、検索した参照オブジェクトの3D情報を利用する手法。

## 著者の主張

- 論文では、テキストに合う参照形状を取得し、そのキーポイントを疎なレイサンプリングで幾何の制約として使う。2D拡散モデルは再学習せず、生成時の最適化に3D事前情報を加える。外観が曖昧な場合は、テンプレートのビュー別パターンに合わせて拡散モデル出力を補正する。著者ページによると、T3Benchの手動一貫性評価で76%を報告している。

## 裏取り・注意点

- 機能と評価値は論文および著者のプロジェクトページに記載された著者らの報告。76%は複数の顔・手足や形状の歪みなどを数える手動評価であり、独立した実測ではない。実機での動作と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 原著論文: https://arxiv.org/abs/2403.09140
著者のプロジェクトページ: https://stellarcheng.github.io/Sculpt3D/

## 変更履歴

- 2026-12-22: 初回登録

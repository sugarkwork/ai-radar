---
name: "Text-Guided Texturing by Synchronized Multi-View Diffusion"
genre: "article"
url: "https://arxiv.org/abs/2311.12891"
published: "2023-11-21"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2134785923485516099"]
fetched_at: "2026-12-21T07:33:34.903532+00:00"
---

# Text-Guided Texturing by Synchronized Multi-View Diffusion

## テーマ

- SyncMVDは、既存の3Dオブジェクトにテキスト指示からテクスチャを生成する手法。複数視点の拡散処理を同期し、表面の模様を視点間で整合させる。

## 著者の主張

- 各ノイズ除去ステップで、重なりのある視点の潜在表現をテクスチャ空間で混合する。著者は比較実験で継ぎ目の少ない詳細なテクスチャを生成できたと報告している。

## 裏取り・注意点

- arXivで同期手法と著者の評価報告を確認した。実用性・再現性は未確認。公開実装のREADMEにはLinuxとNVIDIA GPUでの開発・テスト、OBJと関連素材の入力、XAtlasによる自動UV展開が記載されている。READMEの実装条件は論文そのものの仕様とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文 https://arxiv.org/abs/2311.12891 — Yuxin Liu、Minshan Xie、Hanyuan Liu、Tien-Tsin Wong。初回投稿2023年11月21日、改訂2025年3月18日。実装README https://github.com/LIU-Yuxin/SyncMVD

## 変更履歴

- 2026-12-22: 初回登録

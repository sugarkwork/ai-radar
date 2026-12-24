---
name: "BVHMesh: Face-First Mesh Generation on a Bounding Volume Hierarchy"
genre: "article"
url: "https://arxiv.org/abs/2612.33031"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "生成品質や実運用での再現性は独立に確認していない。ベンチマーク値と性能の説明は論文著者による報告であり、実機での独立測定ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ssh4net/status/2135589351509856318"]
fetched_at: "2026-12-24T07:15:26.960398+00:00"
---

# BVHMesh: Face-First Mesh Generation on a Bounding Volume Hierarchy

## テーマ

- 画像または点群を条件に、編集可能なアーティスト向け3Dメッシュを生成する研究。

## 著者の主張

- 著者らは、OctBVHで三角形を階層的に表現し、階層VAEと条件付きフローマッチングで三角形集合を生成した後、EdgeMatchで半辺の接続を復元するBVHMeshを提案している。論文ページの概要では、Toys4Kで点群・画像条件の生成を評価し、点群条件では非多様体エッジ比率0%、MeshFlowは11.50%、10,000面超でも1メッシュ約15秒と報告している。これらは著者による報告値。

## 裏取り・注意点

- arXivの一次資料で論文タイトル、著者、2026-12-20の投稿日、手法概要と報告値を確認した。本文は研究論文であり、利用手順や実用環境での再現性、生成物の制作適性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.33031

## 変更履歴

- 2026-12-24: 初回登録

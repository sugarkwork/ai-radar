---
name: "Nonverbal Interaction Detection"
genre: "article"
url: "https://arxiv.org/abs/2407.08133"
published: "2024-07-11"
flags: ["unverified"]
risk_notes: "性能値は論文著者による実験報告で、ここでは独立再現していない。論文ページは2026-12-26にv3へ改訂されているため、記載内容は版により異なる場合がある。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/arnaudmercier/status/2138466563812430170"]
fetched_at: "2026-12-31T04:58:30.471294+00:00"
---

# Nonverbal Interaction Detection

## テーマ

- 画像内の非言語的な社会的相互作用を検出する研究。NVIデータセット、個人・グループ・相互作用の組を予測するNVI-DETタスク、およびハイパーグラフを用いるNVI-DEHRモデルを提示している。

## 著者の主張

- 著者らは、個人間およびグループ間の関係を複数スケールのハイパーグラフでモデル化し、相互作用の特徴学習に使う構成を提案。論文ではNVI上の比較実験で、NVI-DEHRのARを検証セット71.20、テストセット74.67と報告している。これらは論文中の著者報告値。

## 裏取り・注意点

- 本文には実装・学習設定として、ResNet-50、6層のTransformer encoder、各3層のinstance/interaction decoder、クエリ数64、ハイパーグラフ5スケール、ハイパーエッジ畳み込み2層、Hungarian matching、および位置合わせ用L1・GIoU損失と分類用focal lossが記載されている。PyTorchで実装し、4基のNVIDIA GeForce RTX 3090 GPUで学習・評価したとの記述もある。実機での再現性や論文の性能値は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（v3、2026-12-26改訂）。公開日はarXivの投稿履歴にある初回投稿日を採用。

## 変更履歴

- 2026-12-31: 初回登録

---
name: "Pruning and Distilling Mixture-of-Experts into Dense Language Models"
genre: "article"
url: "https://neurips.cc/virtual/2026/poster/150472"
published: "2026-05-27"
flags: ["unverified"]
risk_notes: "NeurIPSの指定ページは今回の取得環境では開けなかった。論文の一次資料で確認した公開日はarXiv初回投稿日（2026-05-27）であり、NeurIPSページ固有の公開日は確認できていない。性能差・学習速度の数値は著者らの実験報告で、独立実測ではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/yuma_1_or/status/2131747526185451649"]
fetched_at: "2026-12-27T09:17:46.776359+00:00"
---

# Pruning and Distilling Mixture-of-Experts into Dense Language Models

## テーマ

- 学習済みMixture-of-Experts（MoE）言語モデルを、通常のDenseアーキテクチャへ変換する方法。

## 著者の主張

- 論文では、専門家をスコア付けして選択・グループ化し、Dense FFNへ結合した後、元のMoEを教師として知識蒸留する枠組みを提示。著者らはQwen3-30B-A3Bで350構成を評価し、パラメータ数を揃えた比較で、約4Bトークンの蒸留後にDense-to-dense pruningより平均下流タスク精度が6.3ポイント高く、学習時間が1.6倍速かったと報告している。これは論文中の実験結果である。

## 裏取り・注意点

- arXiv掲載の論文要旨で変換手順、評価対象および数値を確認。論文ページにはNeurIPS 2026採択（Oral）との記載がある。実験結果は著者らの報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv）: https://arxiv.org/abs/2605.28207
指定されたNeurIPSページ: https://neurips.cc/virtual/2026/poster/150472

## 変更履歴

- 2026-12-27: 初回登録

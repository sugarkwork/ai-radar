---
name: "Pruning and Distilling Mixture-of-Experts into Dense Language Models"
genre: "article"
url: "https://arxiv.org/abs/2605.28207"
published: "2026-05-27"
flags: ["unverified"]
risk_notes: "論文の性能値は著者らの評価結果であり、独立した実測ではない。投稿にあるRaon-1 nanoのモデル仕様や韓国語・英語対応、配布条件はこの論文の記載からは確認していない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Krafton_AI/status/2120520399322861960"]
fetched_at: "2026-12-03T11:16:03.032393+00:00"
---

# Pruning and Distilling Mixture-of-Experts into Dense Language Models

## テーマ

- Mixture-of-Experts（MoE）モデルを標準的な密モデルへ変換する手法を提案する研究論文。

## 著者の主張

- 著者らは、専門家をスコア付けして選択・グループ化し、密なFFNに結合した後、MoE教師モデルからの知識蒸留で調整する枠組みを提示している。Qwen3-30B-A3Bで選択・グループ化・スケーリング方法を組み合わせた350設定を評価し、Qwen3-30B-A3B、DeepSeek-V2-Lite、GPT-OSS-20Bで多様性を考慮したスコアリングが既存手法を上回ったと報告。パラメータ数を揃えた比較では、約40億トークンの蒸留後、平均下流精度がdense-to-dense pruningより6.3ポイント高く、学習時間は1.6倍速かったとする。

## 裏取り・注意点

- 上記の手法・評価・数値はarXiv掲載論文の要旨に記された著者らの報告。独立した再現や実機での確認はしていない。投稿文で言及されたRaon-1 nanoの個別仕様や公開重みの詳細を裏付ける資料としては扱っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2605.28207

## 変更履歴

- 2026-12-04: 初回登録

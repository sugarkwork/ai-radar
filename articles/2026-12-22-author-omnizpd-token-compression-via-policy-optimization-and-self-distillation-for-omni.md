---
name: "OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning"
genre: "article"
url: "https://arxiv.org/abs/2612.36580"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2135706249819766917"]
fetched_at: "2026-12-23T12:30:06.496882+00:00"
---

# OmniZPD: Token Compression via Policy Optimization and Self-Distillation for Omni-Modal Reasoning

## テーマ

- 音声・映像を扱うマルチモーダルLLMの入力トークン圧縮。方策最適化と自己蒸留を組み合わせるOmniZPDを提案する。

## 著者の主張

- 言語モデル本体を固定し、トークン選択器を学習する。正答と自己蒸留の信号を利用して、圧縮前後の推論予測の一貫性を促す。著者は音声・映像トークンを20%に削減した際、全入力時の精度の91.8%を維持し、prefillが2.79倍高速化したと報告している。

## 裏取り・注意点

- 数値は論文著者の実験報告。prefillの高速化は応答生成を含む全体の高速化を意味しない。実用性・再現性は未確認（unverified）。予測の一致だけでは推論の根拠が保持されたことまでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv:2612.36580。Naiming Liuほか。2026年12月22日投稿。https://arxiv.org/abs/2612.36580

## 変更履歴

- 2026-12-23: 初回登録

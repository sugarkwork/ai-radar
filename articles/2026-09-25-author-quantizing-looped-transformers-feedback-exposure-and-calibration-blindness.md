---
name: "Quantizing Looped Transformers: Feedback Exposure and Calibration Blindness"
genre: "article"
url: "https://arxiv.org/abs/2609.30820"
published: "2026-09-25"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138964104308003221"]
fetched_at: "2027-01-01T13:40:13.905699+00:00"
---

# Quantizing Looped Transformers: Feedback Exposure and Calibration Blindness

## テーマ

- ループ型Transformerなど、同じ重みを再帰ステップ間で共有するモデルに対するポストトレーニング量子化（PTQ）。

## 著者の主張

- 著者は、量子化誤差が恒等経路を持たないループ入口アダプターに入ると後続ステップへフィードバックされやすい現象を「feedback exposure」と呼ぶ。また、step-0の活性だけで校正した1-step GPTQでは、後段の再帰で使われる入力方向が校正で十分重み付けされない「calibration blindness」が起きると論じる。論文要旨では、7種類のループ型アーキテクチャの9チェックポイントで、再帰ステップ間のGPTQ Hessian蓄積が1-step GPTQとRTNを上回ったと報告している。これらは論文著者による実験結果の主張で、独立した再現確認ではない。

## 裏取り・注意点

- arXivの論文ページで著者、v1提出日、v2改訂日、要旨、採択コメントを確認。ページにはICLR 2027採択との記載がある。登録上の公開日は初回提出日。今回確認した論文本文の結果は著者報告として記載し、独立実測とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要旨・著者・提出履歴）: https://arxiv.org/abs/2609.30820

## 変更履歴

- 2027-01-01: 初回登録

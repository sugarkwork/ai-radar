---
name: "Catalyzed Finetuning: Simulating Pretrained Models Improves Continual Learning for Post-Trained Models"
genre: "article"
url: "https://arxiv.org/abs/2612.34081"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "論文はプレプリントであり、記載された効果は著者らの実験報告。独立した再現・実用条件は未確認。投稿文の「推論能力がさらに向上するケース」について、論文要旨は既存タスクを損なわず新規タスクの性能を高めたと報告しているが、投稿文の表現どおりの一般的な推論能力向上を示すとは限らない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/YuYoshimuta/status/2135630402240823690"]
fetched_at: "2026-12-24T04:50:43.263957+00:00"
---

# Catalyzed Finetuning: Simulating Pretrained Models Improves Continual Learning for Post-Trained Models

## テーマ

- post-training済み言語モデルに新しいタスクを学習させる際の、既存能力の忘却を抑える継続学習手法。

## 著者の主張

- 著者らは Catalyzed Finetuning を提案する。post-trainedモデルを事前学習データで短く追加学習して模擬モデルを作り、その模擬モデルを新タスクでfine-tuneした後、その新タスク学習による重み差分だけを元のpost-trainedモデルへ適用する。論文は、証明生成・難問数学・科学推論・モデルの信念調整の4設定で評価し、比較手法より新タスクの改善幅が大きく、post-trainedタスクの性能を損なわなかったと報告している。これらは論文著者の実験結果であり、独立実測ではない。

## 裏取り・注意点

- arXiv掲載の論文本文で手法の式・手順と評価設定を確認した。投稿文の「推論能力がさらに向上するケース」は、論文要旨の「post-trained tasksを損なわず新タスクを改善」という報告と同一の主張とは限らない。プレプリントの実験結果であり、独立再現や実用環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文ページ](https://arxiv.org/abs/2612.34081)

## 変更履歴

- 2026-12-24: 初回登録

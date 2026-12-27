---
name: "MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing"
genre: "article"
url: "https://arxiv.org/html/2612.15402v1"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "プレプリント著者らの実験報告であり、独立した再現確認は未確認。報告された改善はLlama-3.1-8B-InstructとARC-Challenge、MASSIVE、HellaSwagの設定に限られ、翻訳・会話一般への効果は確認されていない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/triangle_chain/status/2131360125940326834"]
fetched_at: "2026-12-27T17:35:04.999131+00:00"
---

# MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing

## テーマ

- 英語など高リソース言語で学習したタスク能力を、低リソース言語へ移すための多言語表現アラインメント手法MAPPを提案する研究論文。

## 著者の主張

- 著者らは、対訳文の中間層表現と、同じ第三言語訳文に対する翻訳尤度差を使って性能差プローブを学習し、そのスコアで対訳データ上のアラインメントを導く方法を説明している。タスク正解ラベルを対訳アラインメント用データに付けずに使える設計とし、ARC-Challenge、MASSIVE、HellaSwagで既存の表現距離・対照学習ベースラインを上回ったと報告。英語のみのタスク教師あり設定ではARC-Challengeの低リソース言語平均が36.6%から最大39.2%になった一方、英語成績は61.3%から59.3%。これらは論文著者らの実験結果である。

## 裏取り・注意点

- 論文§4.1の手順では、凍結したLLMに高・低リソース言語の対訳文それぞれから同一の第三言語・同一の参照訳を出すよう指示し、参照訳の対数尤度差を教師信号にしてプローブを学習する。学習済みプローブは、第三言語参照訳や下流タスクの正解ラベルを使わない二言語対訳上のアラインメントを誘導し、タスク学習と交互に実施する。論文の評価はLlama-3.1-8B-Instruct等の記載された実験構成に基づく。独立した再現性や他モデル・他用途での効果はこの資料から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料：arXiv論文本文。公開日 2026-12-09。

## 変更履歴

- 2026-12-27: 初回登録

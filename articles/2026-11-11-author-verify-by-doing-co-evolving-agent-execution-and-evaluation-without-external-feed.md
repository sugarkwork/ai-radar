---
name: "Verify by Doing: Co-Evolving Agent Execution and Evaluation without External Feedback"
genre: "eval"
url: "https://arxiv.org/abs/2611.15276"
published: "2026-11-11"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/N01ennn/status/2122687063115899207"]
fetched_at: "2026-12-23T02:27:57.148969+00:00"
---

# Verify by Doing: Co-Evolving Agent Execution and Evaluation without External Feedback

## テーマ

- 外部の正解ラベルやタスク成績を使えない状況で、実行エージェント（Actor）と検証役（Evaluator）の手順をタスク内の観察結果に基づいて更新する方法を扱う研究論文。

## 著者の主張

- 著者らはVerify by Doing（VbD）を提案し、Evaluatorが成果物や環境状態を調べ、要件ごとに確認結果と不確実性を記録する手順を示す。更新案は、同じ候補群を用いた比較やActorの新しい試行で評価し、Evaluatorの採用とActorの採用を別々に判断する。論文ではベンチマーク実験で比較手法を上回ったと報告しているが、これは著者らの実験結果であり、独立した再現確認ではない。

## 裏取り・注意点

- 論文本文に手順と判断条件が記載されている。著者らは、共通候補上でEvaluatorの報告を比較し、Actorの変更はその変更案が生成した新しい出力への裏付けを条件に採用すると説明する。Claude Code向けのスキル集であること、またはX投稿に列挙された20項目との対応は確認できない。実用上の効果や再現性は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文: https://arxiv.org/abs/2611.15276

## 変更履歴

- 2026-12-23: 初回登録

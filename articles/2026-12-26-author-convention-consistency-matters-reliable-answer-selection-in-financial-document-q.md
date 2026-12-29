---
name: "Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering"
genre: "eval"
url: "https://arxiv.org/abs/2612.42942"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "論文が示す関連リポジトリにはアクセスできず、READMEの内容と利用条件は確認できなかった。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/arnaudmercier/status/2137864625987223712"]
fetched_at: "2026-12-29T14:01:07.179930+00:00"
---

# Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering

## テーマ

- 財務文書の質問応答において、資料の版、対象期間、データ項目、計算方法などの解釈を一貫させ、回答候補を選択する方法を扱う研究論文。

## 著者の主張

- 著者らは、並列検索、コードによる計算、明示的な解釈方針、回答候補の選択を組み合わせた階層型エージェントを提案している。OfficeQA Pro v2の非公開問題を使うライブ競技で、共通モデルにClaude Opus 4.8を使った際の正答率は、自方式51.1%、Claude Code 32.2%、Databricks Genie 34.4%だったと報告している。関連資料を取得して正しく計算しても、参照回答と異なる解釈を選ぶ場合があるとも述べている。

## 裏取り・注意点

- 評価値は論文著者の報告であり、独立実測ではない。対象は特定の財務文書QA競技であり、他のデータや設定への一般化は確認していない。提案手法の実用性・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・概要: https://arxiv.org/abs/2612.42942 。論文は関連コードの公開先として https://github.com/yuwei-cheng/agent_design を挙げているが、今回READMEは取得できなかった。

## 変更履歴

- 2026-12-29: 初回登録

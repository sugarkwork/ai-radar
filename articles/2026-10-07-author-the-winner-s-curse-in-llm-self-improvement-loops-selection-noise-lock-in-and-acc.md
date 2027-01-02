---
name: "The Winner's Curse in LLM Self-Improvement Loops: Selection Noise, Lock-in, and Acceptance Rules"
genre: "article"
url: "https://arxiv.org/abs/2610.09239"
published: "2026-10-07"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2126263263390286227"]
fetched_at: "2027-01-02T01:05:21.434218+00:00"
---

# The Winner's Curse in LLM Self-Improvement Loops: Selection Noise, Lock-in, and Acceptance Rules

## テーマ

- 小規模な評価セットで変更案を採点し、良いスコアの案を採用するLLM自己改善ループにおける、測定ノイズ、選択バイアス、改善の過大評価を調べる。

## 著者の主張

- 著者らは、Qwenモデルが指示を書き換える実験などで、選択用データを繰り返し使うと選択セット上の改善が保留データ上の改善を上回ると報告する。事前登録研究では、選択項目数16件の場合に最終選択スコアが保留データ精度を13〜20ポイント、256件の場合に1〜5ポイント上回ったという。著者らは、選択に使っていない64件で開始時と現在の指示を採点すると平均的な報告バイアスは取り除けるが、個々の推定には約6ポイントのずれが残ると述べ、改善幅と不確実性の併記を提案している。これらは論文内の実験結果・著者の解釈であり、独立した再現確認ではない。

## 裏取り・注意点

- arXivの論文ページでタイトル、著者、要旨、投稿日を確認。ページには34ページの論文と実験コード・保存記録を含む補足ファイルが掲載されている。要旨に記載された結果の一般化や再現性はここでは独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2610.09239

## 変更履歴

- 2027-01-02: 初回登録

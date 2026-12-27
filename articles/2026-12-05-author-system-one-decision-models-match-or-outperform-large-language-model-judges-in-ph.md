---
name: "System One Decision Models Match or Outperform Large Language Model Judges in Physician-Validated Rubric Grading at a Fraction of the Cost"
genre: "article"
url: "https://arxiv.org/abs/2612.09244"
published: "2026-12-05"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2131336735380603266"]
fetched_at: "2026-12-27T19:09:10.467598+00:00"
---

# System One Decision Models Match or Outperform Large Language Model Judges in Physician-Validated Rubric Grading at a Fraction of the Cost

## テーマ

- 医師のルーブリックを使った臨床会話評価で、System One判断モデルとLLM judgeを比較したベンチマーク論文。

## 著者の主張

- 著者らは、180件の模擬医師・患者会話、10疾患、8,496件のルーブリック評価を用い、判断モデル7種とLLM judge 2種を医師・医学生による参照評価と比較した。採点は会話とJSON形式のルーブリックをモデルに渡し、各judgeを3回実行して多数決、判断モデルは「met」の確率0.5以上をmetとする手順。論文の報告ではJev 1.14の一致率は98.0%、Gemini 3.8 Flashは94.0%。180会話を採点する費用はそれぞれUSD 0.21とUSD 15.00、会話あたりの中央値時間は約11秒と約130秒だった。これらは当該実験の結果であり、一般的な性能・料金の保証ではない。

## 裏取り・注意点

- 出典はarXiv掲載の論文本文。著者らは、会話が模擬データであること、インド諸言語の会話も採点前に英語へ翻訳したため各judgeをインド諸言語の本文で試していないこと、参照評価に複数医師間のばらつきを反映できていないことを制約として挙げる。また、有害な管理助言を検出するペナルティ項目は今回の標本で発火せず、その検出性能は評価されていない。論文に記載された比較結果・価格・時間について、ここでは独立再現や実機検証を行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.09244
本文（v1）: https://arxiv.org/html/2612.09244v1

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents"
genre: "article"
url: "https://arxiv.org/abs/2610.11464"
published: "2026-10-08"
flags: ["unverified"]
risk_notes: "入力されたX投稿の「10本の論文」紹介やHarness-Delta Attributionの説明は、このarXiv論文の内容と一致しません。本資料は自己改善エージェントの検証器を扱う別の論文です。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126263263390286227"]
fetched_at: "2027-01-02T01:06:29.433470+00:00"
---

# Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents

## テーマ

- 自己改善エージェントの評価に使う検証器（verifier）自体を、失敗例から作る小さな検出器の組み合わせとして進化させ、検証器の品質を別途評価する手法。

## 著者の主張

- 著者らは、検証器を10件のアンカー付き参照例と未ラベル出力上の合意に基づいて選び、エージェントのタスクスコアでは選ばない方式を提案しています。論文の要旨では、MBPP+で手作業の初期構成よりheld-out agreementが+0.21となったと報告しています。また、アンカーによるガードを外すと常に合格を返す検証器に崩れる一方、その検証器でもスキル学習のタスクスコアは同程度になり得ると述べています。これらは論文中の実験結果に関する著者の報告です。

## 裏取り・注意点

- arXiv掲載の要旨と書誌情報を確認しました。論文は検証器の一致度とエージェントのタスクスコアを別の評価対象として扱い、タスクスコアだけでは検証器の妥当性を保証できないと論じています。入力されたX投稿にある「10本の論文」一覧・Harness-Delta Attributionの記述は、本論文の題名・要旨とは一致しません。本文の実験結果は著者による報告であり、独立した再現確認を示すものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ（要旨、著者、投稿日、論文本文へのリンク）：https://arxiv.org/abs/2610.11464

## 変更履歴

- 2027-01-02: 初回登録

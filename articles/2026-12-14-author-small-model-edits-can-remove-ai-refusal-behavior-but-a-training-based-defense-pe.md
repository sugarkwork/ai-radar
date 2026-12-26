---
name: "Small model edits can remove AI refusal behavior, but a training-based defense persists"
genre: "article"
url: "https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/"
published: "2026-12-14"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2132633486460965367"]
fetched_at: "2026-12-26T11:52:54.284606+00:00"
---

# Small model edits can remove AI refusal behavior, but a training-based defense persists

## テーマ

- 拒否動作を重み編集で取り除いた後も、有害な質問への回答を信頼しにくくする学習ベースの防御「Fool’s Gold」の検証。

## 著者の主張

- Microsoft Researchの記事は、Fool’s Goldを、有害な質問に対して一見有用でも重要な誤りを含む回答を出すよう学習させる方法と説明している。記事によると、評価したモデルでは、拒否動作を編集で除いた後も有害な質問への有用そうな回答の53〜96%に重要な誤りが残り、防御なしのモデルでは0〜32%だった。通常タスクの性能はMMLUで元モデルとの差が0.1点以内、IFEvalでは同等以上と報告している。これらは記事著者による実験結果の報告。

## 裏取り・注意点

- 記事では、Fool’s Goldの評価版はシミュレーションしたabliterationに対して学習され、別の編集攻撃でも防御効果が残るかを検証したと説明している。結果は記事に記載されたモデル、ベンチマーク、攻撃条件に関する著者の報告であり、一般のモデルや攻撃条件すべてに同じ結果が当てはまることを示すものではない。実用性や再現性は独立には確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Microsoft Research公式記事（Mark Russinovich、2026-12-14）: https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/

## 変更履歴

- 2026-12-26: 初回登録

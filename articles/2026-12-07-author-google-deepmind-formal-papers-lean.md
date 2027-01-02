---
name: "Google DeepMindの「Formal Papers」とLean形式化に付いた「不成立」記録を解説する記事"
genre: "article"
url: "https://www.sbbit.jp/article/cont1/189093"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "記事の約2万5千件・815件などの件数は特定時点の報道値であり、更新で変動する。記事の「Gemini 4」記述は、今回確認した公式READMEではモデル名まで確認できない。READMEは形式化の誤りや翻訳上の問題を明記しているが、個々の件数や記事内の個別事例を独立に検証したものではない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/nichimath/status/2130222523971493952"]
fetched_at: "2027-01-02T02:22:53.308570+00:00"
---

# Google DeepMindの「Formal Papers」とLean形式化に付いた「不成立」記録を解説する記事

## テーマ

- Google DeepMindの「Formal Papers」は、数学・コンピュータサイエンス分野の著作をLean 4で形式化する公開プロジェクト。記事は収録規模や「Refuted Key Results（反証された主要結果）」の記録を紹介し、形式化結果の読み方と限界を説明する。

## 著者の主張

- 記事は、Leanが形式化後のコードの論理的整合性を検査しても、AIによる定義や定理の記述が元資料の意図を忠実に表しているかまでは保証しないと説明する。また、記事が示す件数や事例は公開時点の集計として扱う。

## 裏取り・注意点

- Google DeepMindの公式READMEは、形式化・文書・個別論文の注記がAIシステムにより自律生成され、誤りがあり得ると明記している。Leanカーネルが証明を検査しても、定義や定理文が元の数学を誤記・単純化・限定する可能性があり、未証明のmegatheoremの記述誤りも検査で捕捉されない場合がある。公式READMEは、形式化ノートを原論文の誤りの主張として読まないよう明示している。したがって「不成立」の記録だけで原論文の誤りが確認されたとはいえない。記事が報じた件数は時点依存で、今回の公式READMEから個別集計値や使用モデル名までは確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文：[ビジネス＋IT](https://www.sbbit.jp/article/cont1/189093)（2026-12-07掲載）。照合資料：[Google DeepMind Formal Papers README](https://github.com/google-deepmind/formal-papers/blob/main/README.md)。

## 変更履歴

- 2027-01-02: 初回登録

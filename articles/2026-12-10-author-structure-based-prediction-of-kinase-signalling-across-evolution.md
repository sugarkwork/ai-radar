---
name: "Structure-based prediction of kinase signalling across evolution"
genre: "article"
url: "https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "論文は査読中のプレプリントで、著者らはコードとモデル重みを最終出版時に公開予定と記載。評価値と生細胞での検証は論文著者らの報告であり、独立再現は確認していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131364455527432694"]
fetched_at: "2026-12-27T17:43:52.840203+00:00"
---

# Structure-based prediction of kinase signalling across evolution

## テーマ

- AlphaFold 3を基盤にしたAlphaFold Kinomeで、タンパク質のリン酸化部位に作用するセリン／スレオニンキナーゼを予測し、候補順位と信頼度を付与する手法を扱う。

## 著者の主張

- 著者らは、キナーゼと標的タンパク質の配列を入力し、AlphaFold 3の重みを固定してLoRAを追加、Mg²⁺とADPを含む複合体表現を用いて候補キナーゼを順位付けすると説明する。構造複合体ではなく順位スコアと較正確率を出力する。著者らの評価では、ヒトの未見部位を372種の活性キナーゼで順位付けした際の既知キナーゼ順位の中央値は12位、分裂酵母では109種中4位。分裂酵母の生細胞実験でも新規予測標的のリン酸化変化を確認したと報告している。

## 裏取り・注意点

- 論文本文で手法、評価プロトコル、評価値、実験検証、データ公開先を確認。結果は論文著者らの報告で、独立再現の確認ではない。対象はセリン／スレオニンキナーゼで、チロシンキナーゼ予測は評価・公開されていない。予測データはAlphaFold Databaseで非商用利用向けCC BY-NC 4.0と記載。論文は査読中のプレプリントで、コードと重みは最終出版時に公開予定とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文PDF（Google DeepMind配布）: https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf
Google DeepMind公式告知（公開日確認）: https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Learning Actions from Few Demonstrations: Evidence Sufficiency, Prediction Certification, and Representational Limits"
genre: "article"
url: "https://arxiv.org/abs/2612.38138"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "評価結果は著者が報告した合成タスク上の実験で、実環境での独立検証ではない。保証は記号入力とラベルが正確で、真の規則が仮説クラスに含まれる条件に依存する。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136160130571936180"]
fetched_at: "2026-12-24T18:31:21.443507+00:00"
---

# Learning Actions from Few Demonstrations: Evidence Sufficiency, Prediction Certification, and Representational Limits

## テーマ

- 少数の実演から行動規則を学ぶ際に、観測データが確定させる予測と、学習器の表現や仮定に依存する予測を区別する。

## 著者の主張

- 著者は、宣言した有限の仮説クラスに合う規則をすべて保持し、要求対象への予測が全候補で一致した場合にのみ認証する枠組みを提示する。候補間で予測が割れる場合は追加の実演を求めるか、予測を保留する。記号的な行動プログラム324個を用いた合成タスク400件では、初期実演を含め3ラベルの予算で、対象予測をすべて認証した割合はTarget EC²が通常条件80.5%、初期曖昧条件55.5%と報告され、global entropyはそれぞれ48.0%、32.5%。一方、対象向け認証を優先すると、要求対象外の文脈で予測精度が低くなる場合も報告されている。

## 裏取り・注意点

- 論文本文には手順が明記されている。候補規則を列挙し、既知の実演と一致する候補だけを残し、対象入力上の出力が全候補で一致するか調べる。一致しなければ、候補間の対象予測の食い違いを減らすクエリを選び、得たラベルで候補集合を更新して判定を繰り返す。候補が空なら矛盾として扱い、予測の一致とみなさない。保証は真の規則が仮説クラスに含まれ、ラベルが正確であることを前提とする。著者は表現クラスから条件が抜けると、全候補が一致しても誤予測が生じうる実験も報告している。数値は論文中の合成実験の報告であり、現実の視覚認識や連続制御への有効性を示す独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文「Problem Formulation」「Evidence Acquisition Framework」「Experimental Methodology」「Results and Analysis」。公開日と論文情報はarXivの概要ページで確認。

## 変更履歴

- 2026-12-24: 初回登録

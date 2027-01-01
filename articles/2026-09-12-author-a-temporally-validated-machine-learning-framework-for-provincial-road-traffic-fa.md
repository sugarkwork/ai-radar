---
name: "A Temporally Validated Machine Learning Framework for Provincial Road Traffic Fatality Prediction in Iran"
genre: "article"
url: "https://arxiv.org/abs/2612.49628"
published: "2026-09-12"
flags: ["unverified"]
risk_notes: "性能値は著者らが報告した結果であり、独立した再現確認ではありません。対象はイランの31州・8年間のデータで、他地域への一般化や政策上の因果的解釈は確認されていません。著者らの概要では、5%水準で独立した関連を示す頑健な政策関連予測因子はなかったとされています。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138971231265112359"]
fetched_at: "2027-01-01T13:11:34.241560+00:00"
---

# A Temporally Validated Machine Learning Framework for Provincial Road Traffic Fatality Prediction in Iran

## テーマ

- イランの州別・都市間道路交通事故死者数を対象に、1年先予測、地域間の汎化、説明変数との統計的関連を別々の評価課題として扱う研究。

## 著者の主張

- 著者らは、31州・8年間の交通、行動、速度関連、気象、死者数データを用い、予測変数を1年遅らせ、拡大型ウィンドウによる入れ子の時間交差検証と直近年のホールドアウト評価を行ったと報告しています。開発期間ではPoisson回帰が最良で、直近年ホールドアウトではLasso回帰が最良だったとのことです。また、州を1つずつ除外する分析で地域移転性を調べ、回顧的推論には交通曝露量・州固定効果・年固定効果を含むプロファイル済み負の二項モデルと州クラスタ標準誤差を用いたと述べています。

## 裏取り・注意点

- arXiv掲載ページの概要で研究設計と著者報告の結果を確認しました。概要には、直近年ホールドアウトでのLassoのR²=0.955、RMSE=59.94、MAE=49.70、Poisson過分散の低減、および5%水準で頑健な独立関連が認められた政策関連予測因子がなかったと記載されています。これらは論文著者の報告で、独立した再現・実機検証ではありません。データ範囲はイランの31州・8年間であり、別地域への適用結果はこの概要からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.49628

## 変更履歴

- 2027-01-01: 初回登録

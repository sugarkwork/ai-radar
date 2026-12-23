---
name: "TriTaP-Bench: Loss Alignment and Cross-Country Generalisation in Effective Tax Rate Forecasting"
genre: "finance-quant"
url: "https://arxiv.org/abs/2612.37012"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "コード・プロトコル・予測結果は査読後に公開予定と著者が記載。独立した再現性は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/arnaudmercier/status/2135708754351911159"]
fetched_at: "2026-12-23T12:17:49.788187+00:00"
---

# TriTaP-Bench: Loss Alignment and Cross-Country Generalisation in Effective Tax Rate Forecasting

## テーマ

- 韓国・米国・日本の上場企業について、翌年の現金・会計上の実効税率を予測するモデルの比較研究。2018～2021年を訓練、2022年を検証、2023～2024年をテストに使用。国内・混合・他国への転用を比較し、転用時のモデル選択には転用元の検証データを使う。

## 著者の主張

- 著者らは絶対誤差を使う学習で比較結果が変わり、TabPFNの中央値予測が18条件中15条件で最良の絶対誤差学習モデルをMAEで上回ったと報告する。過去の税率を入力に加えた場合の効果や、国ごとの混合学習の違いも示している。

## 裏取り・注意点

- 本文で時系列分割、訓練データに基づく前処理、欠損値処理、5シードでの再学習を確認した。数値は著者報告。絶対誤差・一部の履歴入力・TabPFNの分析は初期結果確認後に追加された。予測精度の比較であり、投資収益や実取引の実績を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載ページ https://arxiv.org/abs/2612.37012 と v1 本文 https://arxiv.org/html/2612.37012v1 。掲載ページの投稿履歴は2026年11月19日。

## 変更履歴

- 2026-12-23: 初回登録

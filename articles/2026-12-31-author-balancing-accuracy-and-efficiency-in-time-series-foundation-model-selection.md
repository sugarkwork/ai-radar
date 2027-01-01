---
name: "Balancing Accuracy and Efficiency in Time Series Foundation Model Selection"
genre: "article"
url: "https://arxiv.org/abs/2612.50098"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "CATSの性能比較は論文著者による報告であり、独立した再現確認はしていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138964515207127122"]
fetched_at: "2027-01-01T13:39:38.443928+00:00"
---

# Balancing Accuracy and Efficiency in Time Series Foundation Model Selection

## テーマ

- 時系列予測向け基盤モデルを選ぶ際の予測精度と実行コストの調整。

## 著者の主張

- 著者らはCATS（Cost-Aware Time-series Selector）を提案する。系列の特徴から、候補モデルを実行する前に使用モデルを選び、選択への確信度が高ければ1モデル、低ければ少数モデルの予測平均を使う設計。特徴量は計算時間を考慮して選び、合成系列だけでセレクターを学習できると説明している。GIFT-Evalとfev-benchでTimeRouter等と比較し、CRPSまたはMASEでの結果と実行時間について著者らが報告している。

## 裏取り・注意点

- 記述と比較結果は論文の要旨に基づく著者報告。独立実測や再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.50098

## 変更履歴

- 2027-01-01: 初回登録

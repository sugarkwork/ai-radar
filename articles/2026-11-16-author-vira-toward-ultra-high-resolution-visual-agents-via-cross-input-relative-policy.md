---
name: "ViRA: Toward Ultra-High-Resolution Visual Agents via Cross-Input Relative Policy Optimization"
genre: "eval"
url: "https://arxiv.org/abs/2611.21605"
published: "2026-11-16"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2122993225028018672"]
fetched_at: "2026-12-23T22:12:55.983336+00:00"
---

# ViRA: Toward Ultra-High-Resolution Visual Agents via Cross-Input Relative Policy Optimization

## テーマ

- 高解像度画像で、視覚モデルが文脈から答えを推測しているのか、画像の細部を読んでいるのかを評価する研究。同じ質問に対し、小さな領域だけを変えた複数の画像を用意し、全画像で正答した割合をセット正解率として測る。ViRA-Benchは編集画像を使い、ViRA-Bench-Realは物理的な変更を撮影した画像を使う。

## 著者の主張

- 著者らはCrossRPOで画像間の学習信号を結び付け、対比セット全体の正答を促す。最大解像度のViRA-Benchでは、同じデータと報酬を使う画像版ごとのGRPOと比較し、セット正解率63.3%対59.3%を報告した。画像の一部を拡大するツールを利用し、9Bモデルの分析では対象を拡大する頻度と読み取り精度を区別している。

## 裏取り・注意点

- 論文本文で対比セットの設計、評価指標、比較条件、実写セットを確認した。公式READMEにはViRA-9BとViRA-27Bの学習・評価・推論コードへの案内がある。数値は著者の実験結果であり、独立実測ではない。セット正解率と単画像正解率は区別する。文書検索への応用では、番号や日付だけを変えた画像を対にして評価する設計が参考になる。業務データでの実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日：https://arxiv.org/abs/2611.21605
論文本文：https://arxiv.org/html/2611.21605
公式コード・README：https://github.com/huawei-lin/ViRA

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Reversing the Matthew Split in KV Retention"
genre: "article"
url: "https://arxiv.org/abs/2612.41245"
published: "2026-12-24"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136370493686948243"]
fetched_at: "2026-12-25T08:05:08.759954+00:00"
---

# Reversing the Matthew Split in KV Retention

## テーマ

- 長文推論のKVキャッシュを圧縮すると、一部の入力では品質を維持できても、別の入力では大きく低下する現象を分析する。Guoli Wu、Zeyi Wenは、既存の圧縮器が保持する位置を複数の基準で再順位付けするRankKVを提案している。

## 著者の主張

- RankKVは追加学習なしで、H2OやSnapKVなどの後段に適用できるという。元の圧縮器の注意スコアを一定割合以上保持する制約の下、入力内のトークンの希少性やvalueベクトルのノルムを利用する。著者らは、要約実験で品質の良かった入力を維持しつつ、品質が大きく低下した入力を改善したと報告している。

## 裏取り・注意点

- 論文本文の手法節と実験節を確認した。結果は著者による評価であり、独立した再現実験は未確認。改善幅はモデル、タスク、キャッシュ予算、評価指標に依存するため、対象環境での効果は保証されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv v1の書誌情報と公開日 https://arxiv.org/abs/2612.41245 、手法・実験・限界を含む本文 https://arxiv.org/html/2612.41245v1

## 変更履歴

- 2026-12-25: 初回登録

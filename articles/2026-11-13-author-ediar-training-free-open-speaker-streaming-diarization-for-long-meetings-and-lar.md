---
name: "eDIAR: Training-Free Open-Speaker Streaming Diarization for Long Meetings and Large Archives via e-means"
genre: "article"
url: "https://arxiv.org/pdf/2611.18529"
published: "2026-11-13"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122951194637165039"]
fetched_at: "2026-12-23T22:26:48.348018+00:00"
---

# eDIAR: Training-Free Open-Speaker Streaming Diarization for Long Meetings and Large Archives via e-means

## テーマ

- 長時間の会議や大量の録音を対象に、固定数の話者スロットを持つニューラル話者分離器を、再学習なしで拡張する研究。スロットで発話区間と重複発話を判定し、全スロット使用後に話者埋め込みを e-means でクラスタリングする。

## 著者の主張

- 著者らは、ストリーミング処理で再クラスタリングする範囲を限定し、数秒間ラベルを修正する方式を提案している。20話者の実験では話者分離誤り率（DER）が66.5%から43.7%に低下したと報告する。録音間の話者紐付けでも e-means の計算速度を評価している。

## 裏取り・注意点

- 数値は論文に記載された著者の実験結果で、独立実測は未実施。実用性と再現性は unverified。著者は、長時間にわたり多数の話者が短く交互に発話する場合に誤りが増えること、録音間の紐付けでは話者数の指定が必要なことを記載している。実録音での話者紐付けには本人の同意が必要とも述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文PDF https://arxiv.org/pdf/2611.18529
書誌情報 https://arxiv.org/abs/2611.18529

## 変更履歴

- 2026-12-23: 初回登録

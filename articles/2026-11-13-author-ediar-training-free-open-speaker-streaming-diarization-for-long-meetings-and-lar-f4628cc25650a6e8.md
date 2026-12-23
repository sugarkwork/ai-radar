---
name: "eDIAR: Training-Free Open-Speaker Streaming Diarization for Long Meetings and Large Archives via e-means"
genre: "article"
url: "https://arxiv.org/abs/2611.18529"
published: "2026-11-13"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122951194637165039"]
fetched_at: "2026-12-23T22:26:43.412912+00:00"
---

# eDIAR: Training-Free Open-Speaker Streaming Diarization for Long Meetings and Large Archives via e-means

## テーマ

- 長時間の会議や音声アーカイブ向けの話者ダイアライゼーション（誰がいつ話したかの推定）。既存の固定スロット型モデルに、話者埋め込みのe-meansクラスタリングを組み合わせる研究。

## 著者の主張

- 著者らは、既存モデルを再学習せず、全スロット使用後にスロット内の埋め込みを分割することで、スロット数を超える話者を扱う方法を提案している。ストリーミング時は再クラスタリングの範囲を制限し、直近のラベルを修正する。論文では長時間会議と録音間の話者対応付けを評価し、条件によって固定スロット方式より誤り率が低く、e-meansがLloydのk-meansより短時間で同程度のクラスタリング品質に達したと報告している。

## 裏取り・注意点

- 手法と評価報告は論文本文で確認。性能値は著者による実験結果で、独立実測は未確認（unverified）。実用性と再現性は未確認。著者は話者が短い発話を頻繁に交代する長時間会議で誤りが増える場合を報告している。録音間の話者対応付けには再識別のリスクがあり、実録音への適用には本人の同意が必要と論文は注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv:2611.18529v1（2026-11-13）。Kyudan Jung、Jihwan Kim、Minwoo Lee、Eunji Shin、Jaegul Choo。概要 https://arxiv.org/abs/2611.18529 本文 https://arxiv.org/html/2611.18529 PDF https://arxiv.org/pdf/2611.18529

## 変更履歴

- 2026-12-23: 初回登録

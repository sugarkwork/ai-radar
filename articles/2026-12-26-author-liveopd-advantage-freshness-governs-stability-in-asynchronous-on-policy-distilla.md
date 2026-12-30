---
name: "LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation"
genre: "article"
url: "https://arxiv.org/abs/2612.42984"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "安定性や速度向上などの数値は著者の論文内報告であり、独立した再現確認は行っていない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138333440273461599"]
fetched_at: "2026-12-30T21:21:39.129468+00:00"
---

# LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation

## テーマ

- 非同期オンポリシー蒸留において、ロールアウト後に古くなった確率を使う場合と、学習時点の学生モデル確率をアドバンテージに使う場合を比較し、安定性との関係を調べる研究。

## 著者の主張

- 著者らは、安定性にはKVキャッシュの再構築よりアドバンテージ基準の鮮度が重要と報告している。アブストラクトでは、数学タスク60実行と64kコンテキストのマルチターンエージェントを評価し、ライブ基準を使った設定が同期蒸留に匹敵しつつ、数学タスクで2.19〜2.25倍、エージェントで6.06〜6.31倍速かったと述べる。これらは論文の著者による報告。

## 裏取り・注意点

- arXiv掲載ページで論文タイトル、著者、提出日、アブストラクトを確認。独立した再現や実機検証は未確認であり、著者報告の数値を一般的な性能保証として扱わないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv 論文ページ: https://arxiv.org/abs/2612.42984

## 変更履歴

- 2026-12-30: 初回登録

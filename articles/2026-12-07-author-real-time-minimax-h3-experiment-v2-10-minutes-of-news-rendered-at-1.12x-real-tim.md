---
name: "Real-time MiniMax H3 Experiment v2: 10 minutes of news rendered at 1.12x real time on one RTX PRO 6000, now without the background flicker"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1yfc0u1/realtime_minimax_h3_experiment_v2_10_minutes_of/"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "処理時間・ちらつき件数・初回合格数は投稿者の報告で、独立した再現確認はない。記載の性能や品質改善はこの環境・設定での主張として扱う。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130154161270345934"]
fetched_at: "2027-01-02T07:34:59.523290+00:00"
---

# Real-time MiniMax H3 Experiment v2: 10 minutes of news rendered at 1.12x real time on one RTX PRO 6000, now without the background flicker

## テーマ

- MiniMax H3を使ったリアルタイム動画生成の継続実験。投稿者は、短いニュース映像クリップを連結し、背景ちらつきの低減と自動検品を組み込む構成を紹介している。

## 著者の主張

- 投稿者の説明では、pi-H3 DWDの2-step設定を832×480、124フレーム（5.17秒）で使い、クリップの始端と終端を同じアンカー静止画にして連結する。プロンプトを事前エンコードし、画像エンコードをキャッシュして、RTX PRO 6000 1台で1クリップ4.6秒と報告。背景にはセグメントのピクセル単位中央値から作ったクリーンプレートを使い、アンカー周辺のマスク外へ適用する。投稿者は背景の目視ジャンプが毎分139回から0回になり、フレームあたり約15 msと述べている。Whisperの単語誤り率とちらつきの自動チェックで不良クリップを再生成し、pi-H3 1.5では87本中81本が初回合格、1.0では59本だったと報告。さらに、ニュース文を serious／neutral／light に分類し、深刻な内容ではニュートラルな静止画から始めて終える運用も説明している。これらは投稿者の報告であり、独立測定ではない。

## 裏取り・注意点

- 本文は投稿者本人の投稿として確認でき、クリップ設定、中央値クリーンプレート、マスク、自動検品の説明がある。投稿内では再現用コードや配布物は示されていない。性能値と改善効果は投稿者の記述に基づく。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [投稿者のReddit記事](https://www.reddit.com/r/StableDiffusion/comments/1yfc0u1/realtime_minimax_h3_experiment_v2_10_minutes_of/)

## 変更履歴

- 2027-01-02: 初回登録

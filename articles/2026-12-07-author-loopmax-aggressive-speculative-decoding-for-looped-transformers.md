---
name: "LoopMax: Aggressive Speculative Decoding for Looped Transformers"
genre: "article"
url: "https://arxiv.org/abs/2612.11533"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "速度向上の数値は著者らの報告であり、独立実測ではない。評価はOuro-1.4B、Ouro-2.6B、Huginn-3.5BをNVIDIA H200上で測定した条件に基づくため、他のモデル・ハードウェア・運用条件での結果は不明。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130499187649188196"]
fetched_at: "2026-12-28T21:20:03.135464+00:00"
---

# LoopMax: Aggressive Speculative Decoding for Looped Transformers

## テーマ

- ループ型Transformerの自己回帰デコードを高速化する投機的デコード手法「LoopMax」の論文。

## 著者の主張

- 著者らは、対象モデルの事前学習済み重みと最終ループのprefix KV cacheを再利用し、浅い深さで複数トークンを下書きする方式を提案している。さらに、再帰深度をまたぐ投機的検証で、複数の下書きブロックを一度の全深度検証にまとめる。論文ではOuro-1.4B、Ouro-2.6B、Huginn-3.5Bを7ベンチマークで評価し、greedy decodingで平均9.9倍、nucleus sampling（temperature=1、p=0.7）で平均7.67倍の速度向上を報告している。

## 裏取り・注意点

- 論文の実験条件は、NVIDIA H200 GPU、バッチサイズ1、Transformers backendなど。著者らの報告値であり、独立した再測定ではない。対象モデルや実行条件が異なる環境で同じ効果が得られるかは確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨: https://arxiv.org/abs/2612.11533
HTML本文: https://arxiv.org/html/2612.11533v1

## 変更履歴

- 2026-12-28: 初回登録

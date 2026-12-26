---
name: "Quantized Reasoning Models Think They Need to Think Longer, but They Do Not"
genre: "article"
url: "https://arxiv.org/abs/2606.00206"
published: "2026-05-29"
flags: ["unverified"]
risk_notes: "投稿にあるQwen4-35B-A3Bの個人検証値（思考トークン57%削減）とllama.cppの設定手順は、この論文ページでは確認していない。論文の12〜23%は複数モデル・量子化方式・ベンチマークでの著者らの報告であり、投稿の個人検証とは別の結果。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2136754456549319119"]
fetched_at: "2026-12-26T22:51:31.210493+00:00"
---

# Quantized Reasoning Models Think They Need to Think Longer, but They Do Not

## テーマ

- 量子化によって推論モデルのchain-of-thought（CoT）が長くなる現象と、過剰思考マーカーへのlogit penaltyによる抑制を扱う研究論文。

## 著者の主張

- 著者らは、選定した過剰思考マーカーに学習不要のlogit penaltyを導入し、5モデル・3量子化方式・5ベンチマークでCoT長を12〜23%削減しつつ、精度を維持または改善したと報告している。量子化モデルの過剰思考エラーは最大58%減少したとしている。

## 裏取り・注意点

- 数値と効果は論文著者らの実験報告。投稿で述べられた個人検証の57%削減やllama.cppでの具体的な設定コマンドを、この論文ページから裏付けることはできない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。2026-05-29提出。

## 変更履歴

- 2026-12-26: 初回登録

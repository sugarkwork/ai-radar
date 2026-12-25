---
name: "Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals"
genre: "article"
url: "https://arxiv.org/abs/2611.31094"
published: "2026-11-23"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2133512954184339706"]
fetched_at: "2026-12-25T05:36:44.271413+00:00"
---

# Unlocking the Power of Loops in Pretrained LLMs with Loop Residuals

## テーマ

- 事前学習済みLLMの層を繰り返し利用するLoopRes。過去のループ出力をAttention Residualsで参照する際、学習可能なループ識別キーと直近Wループに限定した残差ウィンドウを導入する。

## 著者の主張

- 著者らは6モデル、3モデル系列、9ベンチマークで改善を報告する。Qwen3-1.7B-Baseでは計算量2倍の設定で、非ループの教師あり微調整（SFT）に対して29.1%の改善とする。これは著者による評価結果。

## 裏取り・注意点

- arXiv本文の第2.4節に手法、第3節と付録Aに評価・学習設定がある。ループ識別キーと残差ウィンドウが主要な変更点。独立実測と実用・再現性は未確認（unverified）。改善率は論文の評価条件に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Zhaoほか、arXiv:2611.31094。初回投稿2026-11-23、v3改訂2026-12-03。本文 https://arxiv.org/html/2611.31094v3

## 変更履歴

- 2026-12-25: 初回登録

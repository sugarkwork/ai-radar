---
name: "Minimax H3 Image: 品質画像にはComfyUI標準ノードだけで十分"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1y0mmkb/minimax_h3_image_for_quality_comfyui_builtin/"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "投稿者は18MP画像と4ステップ構成を報告しているが、同じ手順を再現できなかったというコメントも複数ある。品質向上の効果と再現性は独立検証されていない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2123734936553472511"]
fetched_at: "2026-12-25T19:39:20.784933+00:00"
---

# Minimax H3 Image: 品質画像にはComfyUI標準ノードだけで十分

## テーマ

- MiniMax H3 ImageをComfyUIで使う際の、標準ノードだけで構成した画像生成ワークフロー。

## 著者の主張

- 投稿者は、LoRAやカスタムノードを使わず、2つのKSampler Advancedを接続する基本構成で、いわゆる不自然なアーティファクトを抑えた18MP画像を生成できたと述べている。コメントでは合計4ステップ（1段目3ステップ、2段目1ステップ）、sampler er_sdeとscheduler betaの組み合わせを紹介している。これは投稿者の報告であり、独立した性能評価ではない。

## 裏取り・注意点

- 投稿本文とコメントには、ワークフローのスクリーンショットや実行録画への案内がある。一方、複数のコメント投稿者が同様の結果を再現できなかったと報告している。品質改善と再現性は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿「Minimax H3 Image - For quality ComfyUI built-in nodes are all you need」。

## 変更履歴

- 2026-12-25: 初回登録

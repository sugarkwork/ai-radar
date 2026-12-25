---
name: "Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model"
genre: "image-gen"
url: "https://arxiv.org/html/2612.18943v1"
published: "2026-12-11"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2133382949915562140"]
fetched_at: "2026-12-25T08:15:53.428611+00:00"
---

# Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model

## テーマ

- 画像生成・単一／複数画像編集・透過画像生成を統合する Qwen-Image-2.1 の技術論文。テキストと画像で異なる因果マスクを使い、入力画像と指示の KV キャッシュを再利用する設計を解説する。

## 著者の主張

- 著者らは、テキストにはトークン単位、画像には画像内の双方向参照を許すチャンク単位の因果マスクを適用する。条件部分の時刻を固定して各ステップで同じ KV を再利用する。図6では NVIDIA H800、40サンプリングステップ、入力・出力ともに1024×1024、参照画像8枚の条件で、全注意250.3秒、キャッシュなし因果注意198.9秒、キャッシュあり37.4秒と報告する。全注意比6.70倍、キャッシュなし因果注意比5.33倍。

## 裏取り・注意点

- 原論文の3.3節と図6の説明で構造、比較条件、数値を確認した。速度は著者による測定であり、独立測定ではない。参照画像8枚の結果を他の枚数や GPU にそのまま適用することはできない。表8には注意機構とキャッシュの比較も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Yin et al., Qwen-Image-2.1, arXiv:2612.18943v1、2026年12月11日提出。本文 https://arxiv.org/html/2612.18943v1 ／ 提出日 https://arxiv.org/abs/2612.18943v1

## 変更履歴

- 2026-12-25: 初回登録

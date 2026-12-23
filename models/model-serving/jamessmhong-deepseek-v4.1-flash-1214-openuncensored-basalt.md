---
name: "DeepSeek-V4.1-Flash-1214-OpenUncensored-Basalt"
genre: "model-serving"
url: "https://huggingface.co/jamessmhong/DeepSeek-V4.1-Flash-1214-OpenUncensored-Basalt"
model: "jamessmhong/DeepSeek-V4.1-Flash-1214-OpenUncensored-Basalt"
license: "mit"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。投稿のDSH改変、340題の回帰試験はこのモデルカードの記載では確認できない。GPU不要という主張はカードの実行例と一致しない。安全性に関する拒否調整が除去された重みのため、信頼できない利用者に公開する場合はアプリケーション側の安全対策が必要と配布者は注意している。"
downloads: 388070
likes: 10
created: "2026-12-15"
updated: "2026-12-17"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mingzi206/status/2133896746568978602"]
fetched_at: "2026-12-23T11:34:17Z"
---

# DeepSeek-V4.1-Flash-1214-OpenUncensored-Basalt

## 出来ること

- Basalt向けにまとめられたDeepSeek-V4.1-Flash-1214の量子化モデル。配布者によれば画像入力用プロジェクター、投機的デコード用モデル、ツール呼び出し対応のトークナイザーを同梱する。拒否率や速度の数値は配布者の測定報告であり、独立検証はしていない。

## 目的・背景

- ローカル研究や開発向けのモデルパック。配布者は元モデルの安全性に関する拒否調整を除去した重みを使用したと説明している。

## 収録ファイル

- UD-IQ2_XXS版は310.2 GB、AD-Q2_K版は359.9 GB。モデルカードに各ファイル名、量子化形式、SHA-256が掲載されている。

## 実行条件

- Basaltが必要。配布者の評価環境はThreadripper 3970X、RTX 5070 Ti 16 GBとRTX 3090 Ti 24 GB、RAM 256 GB。単一GPU向けの記載もあるが、24 GB以上を推奨し、16 GBには条件が付く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元のモデルカードでパックの容量とチェックサムを確認し、Basaltの対応環境と実行条件を参照する。モデルカードには単一GPUと2 GPU構成の起動例が掲載されている。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "LFM3-1.7B-DFlash2"
genre: "model-serving"
url: "https://huggingface.co/LiquidAI/LFM3-1.7B-DFlash2"
license: "other"
flags: ["unverified"]
risk_notes: "モデルカードと公式記事の速度値はLiquid AIによる測定。速度向上は推論エンジン、機器、量子化、ドラフトツリーの設定に依存する。公開推論エンジンの対応状況についてはモデルカードの記述を確認し、別配布のGGUF版の仕様は本モデルに流用していない。"
model: "LiquidAI/LFM3-1.7B-DFlash2"
downloads: 319
likes: 24
created: "2026-12-04"
updated: "2026-12-21"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135228591105307005"]
fetched_at: "2026-12-22T13:20:00+00:00"
---

# LFM3-1.7B-DFlash2

## 出来ること

- LFM3-1.7Bの投機的デコード用ドラフトモデル。15トークン分の候補を並列に生成し、対象モデルがトークンツリーを一度の順伝播で検証する。単独の文章生成モデルとして利用する構成ではない。

## 目的・背景

- 対象モデルによる逐次生成の負担を減らすための補助モデル。公式説明では、対象モデルが候補を検証し、サンプリング時には対象モデルと同じ出力分布を保つ方式を採用している。Liquid AIは4ビットのLFM3-1.7Bで、Apple M5 Maxでは400から1,353 tokens/s、Galaxy S26 Ultraでは39.5から177.9 tokens/sへの向上を報告している。バッチサイズ1、温度0.1、top-k 50、繰り返しペナルティ1.1で、入力処理時間を除くデコード速度。AppleとGalaxyでは推論実装とツリーサイズが異なる。

## 収録ファイル

- BF16のSafetensors形式のドラフト重み（338.8Mパラメータ）とconfig.jsonによるアーキテクチャ設定。トークン埋め込みと出力ヘッドは実行時に対象モデルと共有するため、このドラフターには収録されない。

## 実行条件

- 対象モデルはLiquidAI/LFM3-1.7B。公式カードのMac向け手順では、M5以降のAppleチップ、Xcode Command Line Tools、uv、lfm3-metalを使用する。公式記事ではiPhone向け実装とSnapdragon 8 Elite Gen 5 NPUでの測定も説明している。NPU用実装の一般配布手順は確認できない。ライセンス表記はLFM Open License v1.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの手順では、lfm3-metalを取得し、ディレクトリへ移動してmakeを実行し、uv run chat.pyで起動する。初回にQ4_0の対象モデルとドラフターをHugging Faceから取得する。uv run chat.py --plainでドラフターなしの比較ができる。手順の出典 https://huggingface.co/LiquidAI/LFM3-1.7B-DFlash2

## 変更履歴

- 2026-12-22: 初回登録

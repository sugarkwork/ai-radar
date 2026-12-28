---
name: "Ergo EXL3 3.08 bpw"
genre: "other"
url: "https://huggingface.co/HawkBearPig/Ergo-EXL3-3.08bpw"
model: "HawkBearPig/Ergo-EXL3-3.08bpw"
license: "other"
downloads: 658
likes: 4
created: "2026-12-02"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "モデルカードによると、公開ランタイムでこのレイアウトを読み込めるものはなく、実行可能な推論環境は未提供。カード記載のテキスト評価はタスク性能の検証ではない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130936462795219403"]
fetched_at: "2026-12-28T03:56:08.814666+00:00"
---

# Ergo EXL3 3.08 bpw

## 出来ること

- Amazon Ergoの重みを平均3.08 bits/weightのEXL3形式に量子化したチェックポイント。モデルカード記載の構成は65個のsafetensorsファイル、合計435.1 GB。

## 目的・背景

- モデルカードは、BF16重み2.2 TBとAmazonのMXFP4版626 GBより小さくし、4台の128 GB統合メモリ機での利用を想定したパックと説明している。作者の説明ではサイズ削減とデコード時の重み読み込み量を抑えるため、層ごとに異なる量子化幅を割り当てている。

## 収録ファイル

- モデルカードによると、各層の重みを収めるlayer-NNN.safetensors、埋め込み・最終Norm・出力ヘッドを含むtop.safetensors、各層の幅を指定するconfig.json、SHA256SUMS、構築・評価スクリプトのtools/を含む。EXL3形式の2、3、4、5、6 bitカーネルが必要とされる。

## 実行条件

- モデルカードでは、4ノード構成でルーテッドexpertが1ノードあたり95.8 GiB、その他の重みが約5.4 GiBと記載。BF16 KVキャッシュは1ノードあたりトークンごとに16 KiB、FP8ではその半分。モデルカードの記載時点で、この独自レイアウトを読み込める公開ランタイムはない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには、現行の公開ランタイムで読み込めないため、ランタイム開発者向けチェックポイントと記載。ファイル形式の説明をもとにローダーを実装する必要がある。作者の量子化・構築手順は別資料のGitHub READMEに掲載されている。

## 変更履歴

- 2026-12-28: 初回登録

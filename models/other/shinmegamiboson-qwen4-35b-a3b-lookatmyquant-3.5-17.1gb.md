---
name: "Qwen4-35B-A3B LookAtMyQuant 3.5+17.1GB"
genre: "other"
url: "https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-17.1GB"
model: "shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-17.1GB"
license: "不明"
downloads: 58339
likes: 57
created: "2026-12-09"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "配布ページでライセンスを確認できず、利用・再配布条件は不明です。メモリ・速度・ベンチマーク値は配布者が掲載した測定・評価結果で、独立検証は未確認です。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/aiaicreate/status/2131357862828052944"]
fetched_at: "2026-12-27T17:39:59Z"
---

# Qwen4-35B-A3B LookAtMyQuant 3.5+17.1GB

## 出来ること

- Qwen4-35B-A3Bの分割量子化チェックポイントを使ってテキスト生成を実行できます。READMEにはApple SiliconのMLXとNVIDIA CUDAでの実行例があり、`stock`、`balanced`、`fast`のルーターモード切替も記載されています。

## 目的・背景

- 配布者は、embeddingとLayer-1 n-gram tableの一部をストレージから読み込む構成により、メモリ使用量を抑えることを目的として説明しています。READMEではモデル名の「17.1GB」はダウンロード全体の容量ではなく、リポジトリ全体を19.93GBとしています。

## 収録ファイル

- Hugging Face配布ページにはモデル設定、チャットテンプレート、packed embedding/head、各層の重みやcold expertファイルなどが掲載されています。READMEではcold expertを`layer_XX_cold.bin`に格納すると説明しています。

## 実行条件

- README記載の実行には`lookatmyquant >= 0.6.2`が必要で、Apple SiliconではMLX、NVIDIA GPUではCUDAを使う手順があります。配布者はピークRAM 3.5GBを掲げていますが、実際の必要容量や速度は環境に依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Apple Siliconでは`pip install --upgrade git+https://github.com/ShinMegamiBoson/lookatmyquant.git`、CUDAでは`pip install --upgrade "lookatmyquant[cuda] @ git+https://github.com/ShinMegamiBoson/lookatmyquant.git"`を実行し、`lamq generate shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-17.1GB --router-mode stock -p "質問" --max-tokens 512 --stats`で生成する手順がREADMEにあります。READMEには`fast`モードとCUDA向けの例もあります。

## 変更履歴

- 2026-12-27: 初回登録

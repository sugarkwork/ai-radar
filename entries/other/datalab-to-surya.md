---
name: "Surya"
genre: "other"
url: "https://github.com/datalab-to/surya"
repo: "datalab-to/surya"
license: "Apache-2.0"
stars: 21688
language: "Python"
created: "2024-01-10"
updated: "2026-12-23"
forks: 1580
open_issues: 12
commits_30d: 22
commit_cadence: "daily"
commits_90d: 35
size_kb: 82019
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134006534317162981"]
fetched_at: "2026-12-23T12:33:21.099815+00:00"
---

# Surya

## 出来ること

- 画像やPDFのOCR、文書レイアウト解析、読み順の推定、表のHTML出力ができる。結果は各ブロックのラベル、位置、HTMLを含むresults.jsonに保存される。

## 目的・背景

- 文書を位置情報付きで構造化し、エージェントなどから扱える形にするためのツール。READMEではベンチマーク結果も報告しているが、精度や速度は独立検証していない。コードはApache-2.0、モデルにはOpenRAIL-Mの表示がある。

## 依存関係

- surya-ocrは推論クライアント。NVIDIA GPUではDockerまたはPodmanとNVIDIA Container Toolkitを使用する。CPUまたはApple Siliconではllama.cppのllama-serverを使用できる。開発時はuvを使用する手順がある。

## 実行条件

- Python 3.10以降。READMEのテスト対象はvLLM v0.25.1、llama.cpp b9037、実験的なMLXではmlx-vlm 0.7.10とtransformers 5.18未満。初回実行時に約1.4GBのモデルを取得し、vLLMではコンテナイメージも必要。READMEによるとtransformers 5.18以降ではアクセント付き文字が破損する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 先に利用環境に合う推論バックエンドを用意する。
```shell
pip install surya-ocr
surya_ocr page.png
```
results.jsonを確認する。PDFや画像・PDFのフォルダーも入力可能。保存先は`--output_dir`で指定できる。

## 変更履歴

- 2026-12-23: 初回登録

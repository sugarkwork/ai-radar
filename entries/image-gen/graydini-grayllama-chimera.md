---
name: "GrayLLAMA-Chimera"
genre: "image-gen"
url: "https://github.com/graydini/GrayLLAMA-Chimera"
flags: ["unverified"]
risk_notes: "Jeverationの生成品質・速度はREADMEから定量的に確認できない。hed/depthでfrom_photo=trueを使う場合の外部アノテーターはネイティブエンジンに含まれない。"
repo: "graydini/GrayLLAMA-Chimera"
stars: 1
forks: 0
open_issues: 0
size_kb: 428335
language: "C++"
created: "2026-12-21"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 27
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135728135337296109"]
fetched_at: "2026-12-23T22:04:41.852822+00:00"
---

# GrayLLAMA-Chimera

## 出来ること

- READMEによると、llama-server内でJeverationの画像生成を実行できる。text_to_image、image_to_image、denseを /generate または /v1/generate で利用できる。Teveration-2の単一GGUFにも対応する。

## 目的・背景

- 既存のGrayLLAMAのggml/llama.cpp基盤とロード済みバックボーンを画像生成に利用する構成。JeverationではPythonバックエンドや別のモデルローダーを使用しないとREADMEは説明している。

## 依存関係

- Jeverationの重みとコーデックは別途取得する。Qwen3.5-4BのGGUFは別途用意する。異なる幅のバックボーンには幅変換ブリッジを利用できる。Teveration-2は必要な各部を単一GGUFに含む。

## 実行条件

- Teveration-2はGPU必須でCPUフォールバックはない。コンテキストは1024トークン。Jeverationで画像入力を使う場合はサーバーのvision projector（--mmproj）を利用する。Teveration-2はGGUF内のvision towerを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Jeveration用のQwen GGUFを用意し、必要ならJEVERATION_BACKBONE_GGUFにパスを設定する。
2. scripts/download-jeveration.sh でアセットを取得・変換する。
3. llama-serverでバックボーンをロードし、POST /generate に {"prompt":"A mountain landscape"} を送る。
4. チャット画面から使う場合はGenerate imageボタンを使う。モデルからの呼び出しにはツールメニューでgenerate_imageを有効にする。

## 変更履歴

- 2026-12-23: 初回登録

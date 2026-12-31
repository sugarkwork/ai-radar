---
name: "HmAI MAGI-2 for ComfyUI"
genre: "video-gen"
url: "https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはAlpha・実験的と説明し、Windowsは未テストとしている。速度・品質の数値はREADME記載の作者測定で、独立検証ではない。非商用利用のみと記載されているため、利用前に同梱ライセンスとAcceptable Use Policyを確認すること。 GitHub APIでライセンスを確認できていません。"
repo: "Hearmeman24/Magi2-ComfyUI-HmAI"
stars: 8
forks: 2
open_issues: 0
size_kb: 1328
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
archived: false
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2138035969517609046"]
fetched_at: "2026-12-31T13:05:01.534713+00:00"
---

# HmAI MAGI-2 for ComfyUI

## 出来ること

- ComfyUI上でMAGI-2を使ったテキストから動画、および画像から動画の生成を行う。READMEには480pの例示ワークフローが記載されている。対応する重みはINT4-ConvRotのみ。

## 目的・背景

- READMEによると、INT4-ConvRot重みを用い、GPUへの重み転送とINT8カーネルなどで処理を高速化するバックエンド。README記載の速度・品質値は作者による測定報告。

## 依存関係

- ComfyUI、Python、PyTorch、Tritonが必要。SageAttentionは任意で、READMEでは導入にCUDA Toolkit（nvcc）が必要とされている。モデルファイルはdownload.pyで取得する手順が記載されている。

## 実行条件

- READMEでテスト済みとされる環境はLinux、Python 3.12、PyTorch 2.11（CUDA 13.0）、Triton 3.6。Windowsは未テスト。重みは合計約305 GBのダウンロード対象とされ、必要メモリはGPU・解像度等で異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIフォルダから、1) `git clone https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI custom_nodes/Magi2-ComfyUI-HmAI`、2) `python -m pip install -r custom_nodes/Magi2-ComfyUI-HmAI/requirements.txt`、3) `python custom_nodes/Magi2-ComfyUI-HmAI/download.py` を実行する。ComfyUIを再起動し、`example_workflows`内のワークフローを開く。

## 変更履歴

- 2026-12-31: 初回登録

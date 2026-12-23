---
name: "Pixel Art Nodes for ComfyUI"
genre: "image-gen"
url: "https://github.com/thalismind/comfyui-pixel-art-nodes"
repo: "thalismind/comfyui-pixel-art-nodes"
stars: 11
forks: 1
open_issues: 0
size_kb: 5733
language: "Python"
created: "2026-12-03"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2135722102447571088"]
fetched_at: "2026-12-23T18:48:16.311742+00:00"
---

# Pixel Art Nodes for ComfyUI

## 出来ること

- READMEによると、Solstice 62MまたはNyx Image 36Mで32×32の透過スプライトを生成できる。LoRAの読み込み、16タイルの地形セット生成、スプライトの整理用ノードも含む。リージョングリッド、アウトペイント、プロンプトブレンド、パレット指定、編集用ノードも紹介されている。

## 目的・背景

- ComfyUIでネイティブなピクセルアートのスプライトやタイルセットを生成するためのカスタムノード。READMEには、スプライト・地形タイル・UI素材をまとめたアセットパック作成の例も掲載されている。

## 依存関係

- 手動導入ではリポジトリのrequirements.txtをComfyUIのPython環境でインストールする。ONNXを使う場合はonnxruntimeまたはonnxruntime-gpuのどちらか一方が追加で必要。

## 実行条件

- ComfyUIが必要。READMEではSolsticeの実行にSolstice Prismテキストエンコーダーを使う場合のVRAM目安を1〜2 GBと説明している。例として掲載されたモデル別のVRAM値はSolstice native 6 GB、Prism encoder 2 GB、Solstice ONNX 6 GB、Nyx native 1 GB。これらはREADME記載値。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerでpublisher `thalisai` の「Pixel Art Nodes」を検索してインストールするか、`comfy node install comfyui-pixel-art-nodes` を実行する。手動の場合はリポジトリを `ComfyUI/custom_nodes/comfyui-pixel-art-nodes` にcloneし、ComfyUIのPythonで `python -m pip install -r requirements.txt` を実行する。ONNX利用時はonnxruntimeまたはonnxruntime-gpu（1.18以上）を追加し、ComfyUIを再起動する。

## 変更履歴

- 2026-12-23: 初回登録

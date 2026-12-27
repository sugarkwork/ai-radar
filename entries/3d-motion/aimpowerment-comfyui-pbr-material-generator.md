---
name: "ComfyUI PBR Material Generator"
genre: "3d-motion"
url: "https://github.com/aimpowerment/ComfyUI-PBR-Material-Generator"
repo: "aimpowerment/ComfyUI-PBR-Material-Generator"
license: "Apache-2.0"
stars: 98
language: "Python"
created: "2026-11-22"
updated: "2026-11-22"
forks: 4
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 52
size_kb: 703
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132083124570054685"]
fetched_at: "2026-12-27T00:59:09.134351+00:00"
---

# ComfyUI PBR Material Generator

## 出来ること

- ComfyUIのノードとして、1枚の画像からbase color（任意のde-lighting付き）、depth/height、normal、roughness、metalness、ambient occlusionの6種のマップを生成するとREADMEに記載されています。球など10種類の形状での3Dプレビュー、HDR/EXR環境マップや独自マップの入力、GLB・OBJ・PNGでの書き出しにも対応するとしています。

## 目的・背景

- PBRマップ生成とインタラクティブな3DプレビューをComfyUI内で行うためのノードです。READMEでは、AIモデルを使わずGPUのshader-style計算でマップを生成すると説明されています。処理速度などの性能は作者の説明で、独立実測ではありません。

## 依存関係

- READMEはThree.js r170を3D描画・操作・GLB/OBJ書き出しに、fflate 0.8.2を圧縮に使用すると記載しています。Three.jsはリポジトリ内に同梱され、実行時の外部CDN要求はないと説明されています。

## 実行条件

- ComfyUIのcustom_nodesへのインストールとComfyUIの再起動が案内されています。READMEにはOS、PythonやComfyUIの対応バージョン、GPUの要件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUI/custom_nodesに配置してComfyUIを再起動します。ComfyUIで「3D/Preview → PBR Material Generator」を追加し、IMAGE入力を接続して実行します。HUDや下部バーでプレビュー設定・形状・照明を調整し、必要に応じてGLBまたはOBJを書き出します。

## 変更履歴

- 2026-12-27: 初回登録

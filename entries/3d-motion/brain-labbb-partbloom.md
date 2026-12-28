---
name: "PartBloom"
genre: "3d-motion"
url: "https://github.com/brain-labbb/PartBloom"
repo: "brain-labbb/PartBloom"
license: "MIT"
stars: 55
language: "Python"
created: "2026-10-22"
updated: "2026-12-03"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 26
size_kb: 35463
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成品質・比較結果・リギング可能性は作者による説明で、独立した実測ではありません。実行にはTRELLIS/DINOv2、指定ウェイト、GPU環境、Blender 4.5以降および利用するモデルプロバイダーの設定が必要です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130716608998093142"]
fetched_at: "2026-12-28T09:44:23.157137+00:00"
---

# PartBloom

## 出来ること

- 単一画像を入力として、Plannerが機能や独立した動きに基づいてパーツを分割し、Builderが共有64³ボクセルキャンバス上で各パーツを構築、Reviewerが形状ターゲットや入力画像とレンダーを比較して修正を行う構成です。その後、TRELLISの拡散モデルでプロキシを詳細化し、パーツごとのメッシュとテクスチャ付きGLBを出力するとREADMEに記載されています。リギング機能は進行中のロードマップ項目です。

## 目的・背景

- LLMエージェントによるパーツ単位の粗い構造構築と、生成拡散モデルによる詳細化を組み合わせる枠組みとして説明されています。READMEでは、単一画像から家具、乗り物、建築物などのパーツ単位アセットを生成する例を紹介しています。品質や比較結果はリポジトリ作者の報告です。

## 依存関係

- READMEのセットアップ手順では、TRELLISとDINOv2のリポジトリ、TRELLIS-image-largeおよびDINOv2のウェイト、CUDA対応PyTorch、spconv、xformersまたはflash-attn、nvdiffrast、Gaussian rasterizer、utils3d、xatlas、trimesh、OpenCVを挙げています。CPU依存関係は `partbloom/requirements-cpu.txt` からインストールします。

## 実行条件

- READMEはGPU環境と、PATHに `blender` を設定したBlender 4.5以降を指定しています。API設定ファイルにプロバイダーURLとAPIキーを記入して実行する例があります。利用可能なプロトコルとしてResponses、Chat Completions、Anthropic、generate_content、Claude Codeを記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGetting startedに従い、TRELLISを指定コミットで取得し、TRELLISのサブモジュールとDINOv2を用意します。指定ウェイトを配置してGPU環境を整え、Blender 4.5以降をインストールします。続いて `pip install -r partbloom/requirements-cpu.txt` を実行し、API設定を作成して、例として `python partbloom/run.py run --image path/to/image.png --api-config my_api.json --model claude-opus-5-5 --reasoning-effort medium --out outputs/my_asset --gpu 0` を実行します。

## 変更履歴

- 2026-12-28: 初回登録

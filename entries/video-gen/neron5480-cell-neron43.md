---
name: "Neron Nodes for ComfyUI"
genre: "video-gen"
url: "https://github.com/neron5480-cell/neron43"
flags: ["unverified"]
risk_notes: "Neron H3 Fastの8GB VRAM対応は作者の想定で、作者が記載する検証環境は16GB VRAM・47GB RAM。8GB環境での動作は未確認。"
repo: "neron5480-cell/neron43"
stars: 5
forks: 2
open_issues: 0
size_kb: 5225
language: "JavaScript"
created: "2026-10-01"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 53
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134102281083822106"]
fetched_at: "2026-12-22T14:59:23.517963+00:00"
---

# Neron Nodes for ComfyUI

## 出来ること

- 作者によると、H3 Full Pipelineは画像とアイデアからローカルLLMでプロンプトを作成し、MiniMax H3で音声付き動画を生成、Clarityで補正してMP4にまとめる。H3 Fastはプロンプトと任意の画像から動画を生成する。Neron Image — Krea 2は画像生成・編集とFlux Fillによるサイズ調整を提供する。

## 目的・背景

- ComfyUIで動画生成、プロンプト作成、フレーム補正を組み合わせるためのノード集。作者はAutoPrompterとClarityを他の動画エンジンにも利用できると説明している。

## 依存関係

- ComfyUIと各機能のモデルが必要。Full Pipelineのモデル容量は作者記載でH3約44.5GB、LLM約11.4GB。画像サイズ調整用のFlux Fillは必要時に別途取得する。

## 実行条件

- H3 Fastの想定環境はVRAM 8GB、RAM 32GB、高速SSD。作者の検証環境はVRAM 16GB、RAM 47GB。各ノードのUIはRU/ENと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI ManagerでNeron H3 Full Pipelineを検索してInstallを選び、ComfyUIを再起動する。README記載のNeron_H3_Full_Pipeline/workflows/Neron_H3_Full_Pipeline.jsonをキャンバスに読み込み、Load Imageに画像、Промтノードに動画のアイデアを入力して実行する。

## 変更履歴

- 2026-12-22: 初回登録

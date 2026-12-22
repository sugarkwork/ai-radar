---
name: "ComfyUI IPAdapter Plus"
genre: "image-gen"
url: "https://github.com/cubiq/ComfyUI_IPAdapter_plus"
repo: "cubiq/ComfyUI_IPAdapter_plus"
license: "GPL-3.0"
stars: 6221
language: "Python"
created: "2023-08-30"
updated: "2025-04-14"
forks: 500
open_issues: 227
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4802
archived: false
flags: ["unverified"]
risk_notes: "作者は2025年4月14日から maintenance only と明記。モデルごとに必要なエンコーダーやLoRAが異なる。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Danmo_lab/status/2135190603780718756"]
fetched_at: "2026-12-22T13:23:55.527547+00:00"
---

# ComfyUI IPAdapter Plus

## 出来ること

- 作者の説明では、参照画像の主体や画風を画像生成に反映できる。ComfyUI用のIPAdapter実装。

## 目的・背景

- 参照画像を条件として生成を制御し、複数の画像で画風を揃える用途に使える。効果の程度はモデルや設定に依存する。

## 依存関係

- ComfyUI、IPAdapterモデル、対応するCLIP Visionエンコーダーが必要。FaceIDにはinsightfaceが必要で、多くのFaceIDモデルには専用LoRAも必要。

## 実行条件

- READMEは最新版のComfyUIを要求する。Unified Model Loaderでは指定のファイル名を使用する。OSや必要VRAMは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUI/custom_nodes/に配置するかManagerで導入する。対応するエンコーダーをmodels/clip_vision、IPAdapterモデルをmodels/ipadapterに配置する。Unified Loader用の名前をREADMEに合わせ、examplesディレクトリのワークフローを参照する。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "NKD VFX Tools"
genre: "3d-motion"
url: "https://github.com/Nekodificador/ComfyUI-NKD-VFX-Tools"
repo: "Nekodificador/ComfyUI-NKD-VFX-Tools"
license: "GPL-3.0"
stars: 209
language: "Vue"
created: "2026-03-02"
updated: "2026-12-22"
forks: 11
open_issues: 3
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 33
size_kb: 22732
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125280789243838815"]
fetched_at: "2026-12-28T06:06:10.931787+00:00"
---

# NKD VFX Tools

## 出来ること

- READMEでは、ComfyUI上でライト、実カメラ、遠近、深度、3D配置を制御して生成画像をアートディレクションするノード集と説明。ノードにはRelight、Normal Detail、Lens Blur、Preview 3D、Projection Pass / Bake Projection、fSpy Camera、Camera Delta Prompt、Perspective Unwarp / Rewarp、Lens Distort、Mask Schedulerが含まれる。各ノードの効果説明はREADMEの記述で、独立した実測結果ではない。

## 目的・背景

- READMEは、プロンプトだけでは照明やカメラ、配置の指定が安定しにくいとして、先にショットを組み、画像と制御マップを生成モデルへ渡す用途を説明している。

## 依存関係

- README記載の要件は、最近のフロントエンドを備えたComfyUI、numpy、trimesh。Perspective RewarpのSeamless EdgesオプションではOpenCVを使用し、未導入でも他の機能は動作するとREADMEに記載。

## 実行条件

- ComfyUI Managerで「NKD VFX Tools」を検索して導入するか、ComfyUI/custom_nodesで公式リポジトリをcloneし、ComfyUIを再起動する手順がREADMEにある。READMEは「Nothing to download, no extra setup」と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI Managerで「NKD VFX Tools」を検索してインストールする。手動の場合はComfyUI/custom_nodesで `git clone https://github.com/Nekodificador/ComfyUI-NKD-VFX-Tools` を実行する。2. ComfyUIを再起動する。3. ノードメニューの「😺NKD Nodes」からノードを使う。

## 変更履歴

- 2026-12-28: 初回登録

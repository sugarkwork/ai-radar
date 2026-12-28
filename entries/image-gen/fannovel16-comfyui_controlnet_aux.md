---
name: "ComfyUI ControlNet Auxiliary Preprocessors"
genre: "image-gen"
url: "https://github.com/Fannovel16/comfyui_controlnet_aux"
repo: "Fannovel16/comfyui_controlnet_aux"
license: "Apache-2.0"
language: "Python"
created: "2023-08-17"
updated: "2026-12-17"
forks: 417
open_issues: 273
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 23
size_kb: 43783
archived: false
stars: 4342
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/y_ruo1/status/2137393533124252131"]
fetched_at: "2026-12-28T08:28:27.472912+00:00"
---

# ComfyUI ControlNet Auxiliary Preprocessors

## 出来ること

- ComfyUI上でControlNet用のヒント画像を作る補助ノード群。READMEには線抽出、深度・法線推定、顔やポーズの推定、オプティカルフローなどが記載されている。多くのプリプロセッサはAIO Aux Preprocessorノードから利用でき、個別ノードでは閾値を設定できる。

## 目的・背景

- ControlNetなどに渡すヒント画像を作成するためのComfyUI用ノードセット。READMEは、各プリプロセッサのコードをControlNetのannotator各フォルダから取り込み、Hugging Face Hubに接続していると説明している。

## 依存関係

- READMEの代替インストール手順では、ComfyUIのcustom_nodes配下にリポジトリを配置し、requirements.txtをpipでインストールする。具体的な依存パッケージ一覧はこの入力のREADME抜粋では確認できない。

## 実行条件

- ComfyUI上で使用する。READMEにはComfyUI Manager経由の導入、またはLinux・Windowsでの手動導入手順がある。手動導入ではComfyUIのcustom_nodes配下への書き込み権限が必要で、portable/venv環境またはsystem Pythonからrequirements.txtをインストールする手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI Managerを導入し、Managerの手順に従ってこのリポジトリをインストールする。手動の場合はComfyUI/custom_nodesでリポジトリをcloneし、comfyui_controlnet_aux内で環境に応じたPythonからpip install -r requirements.txtを実行してComfyUIを起動する。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "ComfyUI-Manager"
genre: "image-gen"
url: "https://github.com/Comfy-Org/ComfyUI-Manager"
repo: "Comfy-Org/ComfyUI-Manager"
license: "GPL-3.0"
stars: 17245
language: "Python"
created: "2023-04-23"
updated: "2027-01-02"
forks: 2738
open_issues: 226
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 208549
archived: false
flags: ["unverified"]
risk_notes: "READMEのmethod 3とmethod 4はComfyUIとManagerをまとめて導入する方法として記載されている。method 3はcomfy-cli経由、method 4はLinux+venv向け。投稿の「ワンクリックでComfyUIをインストール」という表現がどの手順を指すかは特定できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AIExplorerTim/status/2126492527205462305"]
fetched_at: "2027-01-02T14:13:20.601766+00:00"
---

# ComfyUI-Manager

## 出来ること

- ComfyUIのカスタムノードをインストール・削除・無効化・有効化できる拡張。Managerの画面からカスタムノードやモデルの一覧を開き、InstallまたはTry Installで導入できる。更新情報の取得後、Install Custom NodesメニューのUpdateから更新を適用する。

## 目的・背景

- ComfyUIの拡張管理を行い、ComfyUI内からノードやモデルの情報へアクセスするためのツール。

## 依存関係

- READMEに記載の導入方法では、既存のComfyUIへ追加する方法、portable版向け手順、comfy-cli経由、Linux+venv向け手順がある。comfy-cli経由はPython 3とGitが前提。Linux+venv向けはpython-is-python3、python3-venv、Gitが前提。

## 実行条件

- ComfyUIのcustom_nodes/comfyui-managerに配置し、ComfyUIを再起動する。READMEにはWindows portable向け、Windows/Linux/macOSでのcomfy-cli手順、Linux+venv向け手順が記載されている。ComfyUIは構成に応じてrun_gpu.shまたはrun_cpu.shで起動できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存のComfyUIに追加する場合、ComfyUI/custom_nodesディレクトリで `git clone https://github.com/ltdrdata/ComfyUI-Manager comfyui-manager` を実行し、ComfyUIを再起動する。画面のManagerを開き、Install Custom NodesまたはInstall Modelsから対象を選びInstallを押す。

## 変更履歴

- 2027-01-02: 初回登録

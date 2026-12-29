---
name: "ComfyUI Easy Image Nodes"
genre: "other"
url: "https://github.com/mengod-gh/ComfyUI-Easy-Image-Nodes"
repo: "mengod-gh/ComfyUI-Easy-Image-Nodes"
license: "MIT"
stars: 3
language: "Python"
created: "2026-06-07"
updated: "2026-12-28"
forks: 1
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 16
size_kb: 109
archived: false
flags: ["unverified"]
risk_notes: "READMEはComfyUI Portableでテストしたと記載するが、他の実行環境での動作は未確認。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/aiaicreate/status/2137556313853043172"]
fetched_at: "2026-12-29T04:05:01.046992+00:00"
---

# ComfyUI Easy Image Nodes

## 出来ること

- READMEによると、単一画像またはフォルダ内の画像を読み込み、画像データ、透過情報、ファイル名、拡張子をワークフローで使える。フォルダ内のTXTファイルを順に読み込み、ファイルごとにワークフローを実行する機能もある。Easy Save ImageはPNG、JPG、WebPで保存でき、設定によりEXIFへ正負のプロンプトを記録する。

## 目的・背景

- 画像やプロンプトの複数ファイルをComfyUIワークフローで順次処理し、進捗をノード上で確認するためのカスタムノード群。これはREADMEの機能説明に基づく要約。

## 依存関係

- READMEに外部依存パッケージの一覧や追加インストール手順の記載はない。ComfyUIのcustom_nodesディレクトリにリポジトリをcloneして再起動する手順が示されている。

## 実行条件

- READMEではComfyUI Portableでテストしたと記載。ComfyUIのcustom_nodesディレクトリでリポジトリをcloneし、ComfyUIを再起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIの`custom_nodes`ディレクトリで`git clone https://github.com/mengod-gh/ComfyUI-Easy-Image-Nodes.git`を実行し、ComfyUIを再起動する。ワークフローでは画像またはフォルダを読み込むノードを配置し、必要に応じて`Run Index Range`を押して範囲処理する。

## 変更履歴

- 2026-12-29: 初回登録

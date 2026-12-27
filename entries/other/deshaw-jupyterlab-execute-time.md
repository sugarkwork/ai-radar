---
name: "jupyterlab-execute-time"
genre: "other"
url: "https://github.com/deshaw/jupyterlab-execute-time"
repo: "deshaw/jupyterlab-execute-time"
stars: 404
forks: 53
open_issues: 11
size_kb: 499
language: "TypeScript"
created: "2020-04-07"
updated: "2026-12-10"
archived: false
license: "BSD-3-Clause"
commits_30d: 4
commits_90d: 6
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:46:15.700549+00:00"
---

# jupyterlab-execute-time

## 出来ること

- JupyterLabでセルの実行時間を表示します。拡張機能はノートブックのメタデータに記録された時間データを表示します。

## 目的・背景

- READMEでは、既存のJupyter Notebook向け拡張に着想を得たと説明されています。D. E. Shaw groupからコミュニティへ提供されたプロジェクトです。

## 依存関係

- README記載の要件はJupyterLab 3.0以上です。開発ビルドにはNode.jsが必要とされています。

## 実行条件

- Python環境ではpipまたはcondaでインストールできます。拡張機能が有効な場合、読み込み時にノートブックのメタデータへ時間記録設定を自動で反映します。失敗時はSettings → Advanced Settings Editor → Notebookで `{"recordTiming": true}` を設定する手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install jupyterlab_execute_time` または `conda install -c conda-forge jupyterlab_execute_time` でインストールします。READMEによると、必要に応じてNotebook設定の `recordTiming` を `true` にします。

## 変更履歴

- 2026-12-27: 初回登録

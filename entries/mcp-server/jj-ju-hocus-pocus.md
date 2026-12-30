---
name: "HocusPocus"
genre: "mcp-server"
url: "https://github.com/JJ-Ju/hocus-pocus"
repo: "JJ-Ju/hocus-pocus"
license: "MIT"
stars: 1
language: "Python"
created: "2026-03-09"
updated: "2026-11-28"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 75127
archived: false
flags: []
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2138356951566180578"]
fetched_at: "2026-12-30T23:35:42.407037+00:00"
---

# HocusPocus

## 出来ること

- MCPクライアントからHoudiniのノードネットワーク作成・変更、パラメータ設定、cook、ジオメトリやUSDステージの読み取り、結果の確認、レンダリング、hipファイルのopen・save・mergeを行う。READMEでは、2.0の`edit`で一連のシーン変更を1回の呼び出し・1つのundo stepにまとめ、`inspect`と`search`で読み取り、`look`で品質レベルに応じたrenderer選択を行うと説明している。cook・render・lookをheadless workerで実行しながらGUIを編集に使える構成も記載されている。

## 目的・背景

- READMEによると、1.xではタスクあたりの呼び出し数と呼び出しごとのデータ量を評価し、従来の「変更ごとに個別のround trip」などの契約を見直した。2.0では一括編集、読み取り用のinspect/search、quality levelによるlookのrenderer選択を導入したとしている。

## 依存関係

- bridgeは標準CPythonと公式`mcp` SDKを使用し、Houdini内で動くhostはstdlibのみとREADMEに記載。bridgeに必要なPython 3.11+は`uv`が提供する。MCPクライアントが必要。

## 実行条件

- SideFX Houdini 22.0以降が必要。READMEでは22.0.466でテストしたと記載し、他の22.xでは`doctor`が警告するとしている。Houdini GUIまたはheadless `hython`でhostを動かす。READMEの導入手順はcheckoutから`uv tool install -e .`を実行する構成。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) リポジトリをcloneしてディレクトリへ移動、2) `uv tool install -e .`、3) `hocuspocus install-houdini`、4) Claude Codeでは`claude mcp add -s user hocuspocus -- hocuspocus-mcp`（Codexは`hocuspocus client-config codex`で設定を表示）、5) Houdiniを再起動、6) `hocuspocus doctor`で導入状態を確認する。

## 変更履歴

- 2026-12-30: 初回登録

---
name: "Stack3D"
genre: "3d-motion"
url: "https://github.com/MacWulf/3dmodelingstack"
repo: "MacWulf/3dmodelingstack"
license: "MIT"
stars: 16
language: "Python"
created: "2026-12-18"
updated: "2026-12-26"
forks: 1
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7072
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能および手順について、実用性・再現性は独立確認されていない。GPU経路と任意モデルの利用可否は対象マシン、互換性、各モデルのライセンスに依存する。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139338425534935185"]
fetched_at: "2027-01-02T14:46:03.031223+00:00"
---

# Stack3D

## 出来ること

- MCP対応エージェント向けのローカル3Dアセット制作ツールキット。参照画像からの3D生成や既存メッシュの取り込み、部品ごとの再構成、Three.jsによる幾何アクセサリー作成とBlenderでの組み立て、PBRテクスチャ、リギング、モーション、検証、GLB出力のワークフローをREADMEが説明している。TRELLIS.2、PartCrafter、UltraTex、UniRigなどはツールキットのルート例として記載。

## 目的・背景

- エージェントがアセットごとにツールと工程を選び、レビュー承認済みの結果から再開できるモジュール式ワークフローを提供する。READMEは、生成・加工・検証の工程を固定パイプラインにせず、選択したローカルツールを実行し、来歴とレビュー用証拠を記録・保持すると説明している。

## 依存関係

- コア導入にはPython 3.11以降が必要。生成にはタスクに応じた任意モデルとネイティブWindows GPUバックエンドの設定が必要になる場合がある。READMEはフル経路にNVIDIA CUDAとBlender、任意のGodot検証を挙げ、モデル重みはコアインストーラーに含まれないとしている。各モデル、重み、データの条件は個別の規約に従う。

## 実行条件

- READMEのQuick startでは、チェックアウトまたは展開済みインストーラーZIPからWindows上で `python install.py --codex` を実行し、その後 `python -I "$HOME/.stack3d/launch.py" doctor` と `python -I "$HOME/.stack3d/launch.py" self-test` を実行する。別のローカルstdio MCPクライアントでは `--codex` を省き、生成された `plugin/mcp.json` のコマンドを使う。READMEはWSL不要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ローカルマシンにPython 3.11以降を用意する。2. Windowsで `python install.py --codex` を実行する。3. `python -I "$HOME/.stack3d/launch.py" doctor` と `python -I "$HOME/.stack3d/launch.py" self-test` を実行する。4. 生成タスクに応じてネイティブWindows GPUバックエンドや任意モデルを設定し、MCPクライアントを再起動して `get_capabilities` と `check_environment` の応答を確認する。

## 変更履歴

- 2027-01-02: 初回登録

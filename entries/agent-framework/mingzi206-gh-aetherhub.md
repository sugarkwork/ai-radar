---
name: "AetherHub"
genre: "agent-framework"
url: "https://github.com/mingzi206-gh/AetherHub"
repo: "mingzi206-gh/AetherHub"
license: "unknown"
stars: 8
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 2
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 892
archived: false
flags: ["unverified"]
risk_notes: "機能・対応環境・手順は公式READMEの記載に基づきます。実用性と再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mingzi206/status/2135778199623909672"]
fetched_at: "2026-12-23T21:24:29.133684+00:00"
---

# AetherHub

## 出来ること

- 公式READMEは、ローカルGPU、自前のSSH接続Linuxマシン、複数のクラウドGPUをまとめて管理し、推論エンジンを使ってオープンソースモデルをデプロイする統合ゲートウェイと説明しています。OpenAI Chat/Responses、Anthropic Messages、Embeddings、Rerank、Images、Videos、Audio、およびStdio MCPの各インターフェースを掲げています。これらはREADME上の機能説明です。

## 目的・背景

- AIエージェントやクライアントから複数の推論エンジンと計算資源を共通のゲートウェイ経由で利用できるようにすることを目的としています。READMEでは、Windowsデスクトップ、Linux無頭サービス、Docker/VPSの実行形態を案内しています。

## 依存関係

- README記載のソース実行手順ではPython仮想環境を作成し、`pip install -e ".[desktop]"`、続けて`frontend`で`npm install`と`npm run build`を実行します。Windows Standalone配布物については、READMEがPython 3.12埋め込み実行環境とデスクトップ依存を同梱すると説明しています。

## 実行条件

- READMEはWindowsデスクトップ、Linux/Meta Muse/WSLの無頭サービス、Docker/VPSを案内しています。Windowsデスクトップのソース実行にはPythonとNode.js系のフロントエンド手順が記載されています。Linux導入例では`bash scripts/install-linux.sh`を実行し、Docker例では`docker compose up -d --build`を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxでは公式リポジトリをcloneして`cd AetherHub`、`bash scripts/install-linux.sh`を実行し、`aetherhub serve --daemon --port 18090`で起動する手順がREADMEにあります。WindowsではReleasesからStandalone ZIPを取得・展開し、`Start-AetherHub.bat`または`启动工作台.cmd`を実行する方法が案内されています。

## 変更履歴

- 2026-12-23: 初回登録

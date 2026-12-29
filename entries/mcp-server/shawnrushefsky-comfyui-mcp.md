---
name: "ComfyUI MCP Server"
genre: "mcp-server"
url: "https://github.com/shawnrushefsky/comfyui-mcp"
flags: ["unverified"]
risk_notes: "提供されたREADME本文は途中で切れているため、詳細な前提条件やソースからの導入手順は確認できていない。"
repo: "shawnrushefsky/comfyui-mcp"
stars: 23
forks: 7
open_issues: 5
size_kb: 499
language: "TypeScript"
created: "2025-12-30"
updated: "2026-01-28"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/falconhere1/status/2130698247207276569"]
fetched_at: "2026-12-29T02:48:34.368577+00:00"
---

# ComfyUI MCP Server

## 出来ること

- MCP対応AIアシスタントからComfyUIのワークフローを実行し、画像・音声・動画などを生成するためのサーバー。READMEには、テンプレート検索・取得・保存、ワークフロー検証とノード構成、モデルや機能の検出、生成キューの確認・キャンセル、SVG描画などのツールが記載されている。

## 目的・背景

- AIアシスタントとComfyUIをつなぎ、ワークフローの実行や構成、セットアップ支援を行うことを目的とする。READMEでは、ComfyUIが起動していない場合にもインストール案内、モデルのダウンロード、サンプルワークフロー取得のツールを提供すると説明している。

## 依存関係

- ComfyUIとMCP対応AIアシスタントを連携先として想定している。READMEにはDockerでの起動例とソースからの導入案内があるが、提供された本文範囲では依存パッケージの一覧を確認できない。

## 実行条件

- READMEはDockerを推奨導入方法として挙げ、ComfyUI Desktopはポート8000、手動インストール版はポート8188を使う場合の設定変更を案内している。対応OSや必要なランタイムの詳細は、提供された本文範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、ComfyUIを用意し、利用モデルを確認した後、モデルに合うテンプレートを検索・取得してワークフローを実行する。AIアシスタント側にはMCPサーバー設定が必要。Docker起動例の接続先URLは提供本文で伏せられているため、具体的な設定値はここでは示せない。

## 変更履歴

- 2026-12-29: 初回登録

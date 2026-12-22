---
name: "ComfyUI_frontend"
genre: "image-gen"
url: "https://github.com/Comfy-Org/ComfyUI_frontend"
flags: ["unverified"]
risk_notes: "投稿にあるv1.63.0の旧サブグラフ修正と未知ノードの管理表示は添付READMEでは確認できない。OS別要件と依存パッケージの詳細も不明。"
repo: "Comfy-Org/ComfyUI_frontend"
stars: 2169
forks: 824
open_issues: 2923
size_kb: 2001979
language: "TypeScript"
created: "2024-06-13"
updated: "2026-12-22"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ahab_developer/status/2135271208329560497"]
fetched_at: "2026-12-22T13:21:16.745841+00:00"
---

# ComfyUI_frontend

## 出来ること

- ノード検索とプレビュー、マスク編集、ノードライブラリ、キュー・履歴表示、キー割り当て変更を提供する。READMEによると、型が合うリンクをウィジェットに落とすと入力へ変換できる。

## 目的・背景

- ComfyUIの公式操作画面。ノードを使った生成ワークフローの編集を支援する。

## 依存関係

- ComfyUIのフロントエンドとして使用する。添付READMEに依存パッケージの一覧はない。

## 実行条件

- READMEではComfyUIの起動スクリプトにフロントエンド指定引数を追加する方法を案内している。最新版のnightlyは日次公開。OSや必要なランタイムのバージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIの起動スクリプトに `--front-end-version Comfy-Org/ComfyUI_frontend@latest` を追加して起動する。READMEによるnightly指定方法のため、安定版を使う場合はこの指定を避ける。

## 変更履歴

- 2026-12-22: 初回登録

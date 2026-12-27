---
name: "Forgeron MCP"
genre: "mcp-server"
url: "https://github.com/jsellam/forgeron-mcp"
repo: "jsellam/forgeron-mcp"
license: "MIT"
stars: 9
language: "Rust"
created: "2026-12-23"
updated: "2026-12-23"
forks: 1
open_issues: 0
commits_30d: 21
commit_cadence: "daily"
commits_90d: 21
size_kb: 3084
archived: false
flags: ["unverified"]
risk_notes: "プレビュー、参照画像比較、各種モデリング・テクスチャ機能の動作はREADMEの説明に基づく。独立した実機検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137065945982218286"]
fetched_at: "2026-12-27T13:34:06.381967+00:00"
---

# Forgeron MCP

## 出来ること

- MCP対応エージェントからローポリ・スタイライズドな3Dモデルを作成し、着色してGLB形式で出力するサーバー。READMEには、ブラウザでのライブプレビュー、参照画像を使った比較と修正、モデリング・テクスチャ機能が記載されている。BlenderはGLBの取り込み先として挙げられている。

## 目的・背景

- ゲーム向けのローポリ素材を、自然言語の指示から作成する用途として紹介されている。READMEは、フォトリアル表現ではなくローポリおよびスタイライズドアート向けとしている。

## 依存関係

- MCP対応AIエージェントが必要。READMEではClaude Codeを例示し、Claude Desktop、Cursor、Windsurf向けのMCP設定例も掲載。モデル作成処理はローカルで動作するとREADMEに記載されている。

## 実行条件

- READMEにmacOS/Linux向けシェルインストーラーとWindows PowerShell向けインストーラー、バージョン確認コマンド、MCP設定手順がある。ライブプレビューの3Dビューアー読み込みにはインターネット接続が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 対応OS向けインストーラーで導入し、`forgeron-mcp --version`で確認。プロジェクト用フォルダーを作成し、利用するMCPクライアントの設定に`forgeron-mcp mcp --project`とフォルダーのパスを指定する。接続後、エージェントにモデル作成、着色、GLB出力を依頼する。

## 変更履歴

- 2026-12-27: 初回登録

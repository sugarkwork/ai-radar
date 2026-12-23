---
name: "Blender AI Bridge"
genre: "mcp-server"
url: "https://github.com/WeLizard/Blender-AI-Bridge"
repo: "WeLizard/Blender-AI-Bridge"
license: "GPL-3.0"
stars: 1
language: "Python"
created: "2026-11-04"
updated: "2026-12-18"
forks: 1
open_issues: 0
commits_30d: 25
commit_cadence: "daily"
commits_90d: 100
size_kb: 8209
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、execute_bpy_scriptはセキュリティ境界となるサンドボックスではない。信頼するAgentのみ接続するよう案内されている。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/plattypuus/status/2134051839771374053"]
fetched_at: "2026-12-23T03:57:59.637784+00:00"
---

# Blender AI Bridge

## 出来ること

- READMEでは、Blenderシーンの情報参照、bpyスクリプト実行、マテリアル等の作成、ビューポート撮影、レンダリング、ジオメトリ計測、ファイル書き出しをAIエージェントから行えると説明している。Blender内のローカルHTTPサーバーと標準ライブラリのみのstdioプロキシを介してMCPリクエストを渡す構成。

## 目的・背景

- AIエージェントからBlenderのシーンを参照・操作できるローカルMCPブリッジを提供するプロジェクト。READMEはホスト型バックエンド、アカウント、テレメトリーを使わないと説明している。

## 依存関係

- README記載では、プロキシに追加Pythonパッケージは不要。参照画像解析機能は任意でローカルComfyUIを利用し、MoGe v2およびSAM3のノード・チェックポイントが必要とされている。

## 実行条件

- README記載の要件はBlender 4.2以降（5.2.2 LTS、Python 3.13でテスト済みと記載）とMCPクライアント。接続は127.0.0.1上のHTTPサーバーと、起動ごとのBearer tokenで構成する。bpyスクリプト実行はサンドボックスではないため、信頼するエージェントのみ接続するようREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、リポジトリをcloneしてルートで `python package_extension.py` を実行し、Blenderの Edit → Preferences → Get Extensions → Install from Disk… から生成された `dist/blender_ai_bridge-0.4.108.zip` を選ぶ。拡張を有効化してパネルからブリッジを起動し、表示されたtokenをコピーする。続いて「Copy MCP Config」でMCP設定をクライアントに貼り付け、Blenderとブリッジを起動してからクライアントを接続する。

## 変更履歴

- 2026-12-23: 初回登録

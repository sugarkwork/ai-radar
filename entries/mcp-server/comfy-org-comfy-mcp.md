---
name: "Comfy MCP"
genre: "mcp-server"
url: "https://github.com/Comfy-Org/comfy-mcp"
repo: "Comfy-Org/comfy-mcp"
license: "unknown"
stars: 447
language: "Python"
created: "2026-07-01"
updated: "2026-12-25"
forks: 70
open_issues: 25
commits_30d: 32
commit_cadence: "daily"
commits_90d: 79
size_kb: 2714
archived: false
flags: ["unverified"]
risk_notes: "確認できたREADME本文はQuickstartの途中で終わっているため、後続の設定例や全ツールの詳細は確認できていない。投稿にある複数ツールを組み合わせた制作効果やMuseでの動作は、このリポジトリのREADMEからは確認できない。ライセンス表示はAGPL-3.0-or-laterまたは商用の選択肢を示すが、提示された本文だけでは各条件の詳細は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136951438597136846"]
fetched_at: "2026-12-26T23:40:19.981545+00:00"
---

# Comfy MCP

## 出来ること

- READMEでは、ComfyUIのワークフロー実行、プロンプトからの画像生成、ジョブの監視・キャンセルと出力取得、動画のコンタクトシートや音声の波形プレビュー、インストール済みノード・モデル・テンプレートの検索、ワークフローの検証・編集・バリエーション作成、ComfyUIの起動・停止・再起動などを説明している。既定ではローカルのComfyUIを対象とし、別マシン上のComfyUIを指定する構成や、ホスト型パートナーモデルを利用する経路も記載されている。

## 目的・背景

- 自分のComfyUIをClaude Code、Claude Desktop、Cursor、その他のMCP対応AIエージェントから操作するためのMCPサーバー。READMEはベータ版とし、stdioでクライアントから起動してComfyUIを操作する構成を説明している。

## 依存関係

- Python 3.10以上。Quickstartではサーバーとエンジンとして `pip install comfy-mcp "comfy-cli>=1.14.0"` を案内し、ComfyUIワークスペース作成には `comfy install` を示している。READMEによるとcomfy-cliはパッケージの宣言依存関係ではなく、実行時にPATHまたはCOMFY_BINで解決される `comfy` コマンドが必要。

## 実行条件

- MCPクライアントがstdioサーバー `comfy-mcp` を起動する。既定では同じマシンのComfyUI（127.0.0.1:8188）を対象とし、ワークフロー実行にはComfyUIを起動しておく。READMEはリモートComfyUIの指定にも触れている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartにある手順：1) `pip install comfy-mcp "comfy-cli>=1.14.0"` を実行し、必要なら `comfy install` でワークスペースを作る。2) `comfy launch` でComfyUIを起動する。3) 利用するAIクライアントの設定にサーバーを追加して再読み込みする。4) エージェントにワークフローJSONの実行を依頼する。READMEの例では `server_info` で起動状態を確認し、`run_workflow` で実行、`fetch_outputs` で結果を取得する。

## 変更履歴

- 2026-12-26: 初回登録

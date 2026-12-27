---
name: "trident-mcp"
genre: "mcp-server"
url: "https://github.com/mordor-forge/trident-mcp"
repo: "mordor-forge/trident-mcp"
license: "Apache-2.0"
stars: 6
language: "Go"
created: "2026-04-14"
updated: "2026-12-26"
forks: 1
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 17
size_kb: 3877
archived: false
flags: ["unverified"]
risk_notes: "生成モデルの所有権は利用するTripoプランに依存するとREADMEに記載。API利用料金や各プランの条件はこのREADMEでは確定できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xueyu1125/status/2131732407040823400"]
fetched_at: "2026-12-27T11:18:37.321468+00:00"
---

# trident-mcp

## 出来ること

- READMEによると、テキスト・単一画像・複数視点画像からのメッシュ生成、参照画像やマルチビュー画像セットの作成、メッシュのテクスチャ付与、リトポロジー、UV展開、セグメント分割、リギング、アニメーション、変換、Gaussian splatの生成に対応。28個のツールの引数と動作はリポジトリ内のdocs/MCP_TOOLS.mdに案内されている。

## 目的・背景

- Tripo 3D APIの文書化・デプロイ済みv3ワークフローをMCPクライアントから使うための、非公式サーバー。出力はローカルのファイルに保存される。

## 依存関係

- Go 1.26以上。Tripo APIキーが必要。Claude Codeでは別途、README記載のClaude Codeプラグインを導入する手順がある。

## 実行条件

- 単一のGoバイナリをstdio経由でMCPクライアントから実行する。TRIPO_API_KEYを設定し、出力先はMODEL_OUTPUT_DIRで指定する（既定値は~/generated_models）。中国リージョンのキーではTRIPO_BASE_URLをhttps://openapi.tripo3d.com/v3に設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、`go install github.com/mordor-forge/trident-mcp/cmd/trident-mcp@latest`で導入し、MCPクライアント設定に実行コマンドとTRIPO_API_KEY、MODEL_OUTPUT_DIRを指定する。Claude CodeではREADME記載のmarketplace追加とプラグイン導入コマンドを使う。タスク作成ツールがtask_idを返し、wait_for_taskで完了を待つと出力ファイルが保存される。task_idを次のツールへ渡して処理を連結できる。

## 変更履歴

- 2026-12-27: 初回登録

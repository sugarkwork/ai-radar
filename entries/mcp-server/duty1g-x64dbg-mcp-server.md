---
name: "x64dbg-MCP Server"
genre: "mcp-server"
url: "https://github.com/duty1g/x64dbg-mcp-server"
flags: ["unverified"]
risk_notes: "READMEでは既定の待受アドレスが 0.0.0.0 とされている。トークン認証は必須と記載されているが、通信の暗号化やネットワーク公開範囲の制御は添付範囲では確認できない。"
repo: "duty1g/x64dbg-mcp-server"
stars: 3014
forks: 352
open_issues: 0
size_kb: 1788
language: "Zig"
created: "2026-08-22"
updated: "2026-11-25"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 15
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/Chenfacai0/status/2134698090838065592"]
fetched_at: "2026-12-20T23:36:57.063019+00:00"
---

# x64dbg-MCP Server

## 出来ること

- x64dbg のネイティブプラグインを HTTP 経由で MCP クライアントに接続する。READMEによると、逆アセンブル、ステップ実行、ブレークポイント設定、レジスタ・メモリの読み取り、モジュールやスレッドの調査などに対応する。Streamable HTTP と SSE を提供する。

## 目的・背景

- AI アシスタントから x64dbg のデバッグ機能を操作するための MCP インターフェース。READMEには calc.exe を使った操作例がある。実測結果としては扱っていない。

## 依存関係

- 利用には x64dbg と MCP クライアントが必要。作者によるとプラグインは Zig 製で、追加のランタイムやフレームワークは不要。

## 実行条件

- Windows 向けの x32・x64 プラグインを提供する。既定ポートは x64 が 9094、x32 が 9095。初回起動時に認証トークンを生成し、各リクエストに要求するとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リリースを取得し、dist/ の内容を x64dbg のルートにコピーする。x64dbg を起動し、MCP クライアントの設定に Streamable HTTP の接続先と認証トークンを指定する。旧式クライアント向けには SSE の設定例もある。

## 変更履歴

- 2026-12-20: 初回登録

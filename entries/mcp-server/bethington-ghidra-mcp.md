---
name: "Ghidra MCP Server"
genre: "mcp-server"
url: "https://github.com/bethington/ghidra-mcp"
repo: "bethington/ghidra-mcp"
license: "Apache-2.0"
stars: 6566
language: "Java"
created: "2025-08-30"
updated: "2026-12-23"
forks: 431
open_issues: 27
commits_30d: 39
commit_cadence: "daily"
commits_90d: 100
size_kb: 17820
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿のツール数227に対し、公式READMEは229 MCP toolsと記載しています。 投稿はツール数を227としていますが、確認したREADMEには229とあります。READMEはバッチ操作によるAPI呼び出し93%削減やSHA-256による文書転送も主張していますが、独立した実測ではありません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2135776921028071457"]
fetched_at: "2026-12-24T08:28:09.918326+00:00"
---

# Ghidra MCP Server

## 出来ること

- READMEは229個のMCPツールを掲げ、Ghidraでの読み取りに加え、リネーム、型付け、コメント、構造作成、スクリプト実行、P-codeエミュレーション、ライブデバッグなどを説明しています。また、バッチ操作、SHA-256関数ハッシュによるバイナリ間のドキュメント転送、Ghidra Server連携、GUI/headlessモードを挙げています。これらの効果や「production-ready」等の評価はREADMEの説明であり、独立検証ではありません。

## 目的・背景

- Ghidraのリバースエンジニアリング機能を、AIツールや自動化フレームワークからMCP経由で利用するサーバーとしてREADMEに説明されています。

## 依存関係

- READMEのQuickstartでは、Ghidra拡張とPython製MCPブリッジの両方が必要とされています。

## 実行条件

- Quickstart記載の前提条件はGhidra 12.2、Java 25、uvです。拡張はビルド対象と同じGhidraバージョンでのみロードするとREADMEにあります。Python対応バージョンとして3.10〜3.13のバッジも掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Ghidra 12.2、Java 25、uvを用意します。2. リリースのGhidra拡張ZIPをGhidraの「File > Install Extensions」から導入し、再起動します。3. 「File > Configure > Utility > Configure」でGhidraMCPPluginを有効にします。4. 同じリリースからブリッジwheelを取得し、README例の`uv tool install <wheel URL>`で導入します。5. MCPクライアントに`bridge-mcp-ghidra`の絶対パスを設定します。詳細とバージョン条件は公式READMEを参照してください。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "Aseprite MCP"
genre: "mcp-server"
url: "https://github.com/asugan/aseprite-mcp-rust"
repo: "asugan/aseprite-mcp-rust"
stars: 68
forks: 2
open_issues: 0
size_kb: 623
language: "Rust"
created: "2026-12-14"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133404318707655166"]
fetched_at: "2026-12-25T07:33:56.943051+00:00"
---

# Aseprite MCP

## 出来ること

- 144個のMCPツールでスプライト作成、ピクセル描画、レイヤー・フレーム・タグ編集、パレットによる陰影付け、アニメーション検査、スプライトシート・JSON・GIFの書き出しを行う。画像プレビューやコンタクトシートの取得、最大128件の一括編集、スナップショットによる復元にも対応するとREADMEは説明している。

## 目的・背景

- Claude Code、Cursor、PiなどのMCPクライアントからAsepriteを操作し、制作結果の確認と修正を繰り返せるようにする。READMEでは8レイヤー、16フレームの制作例と書き出しファイルを紹介している。実際の編集はAsepriteが行う。

## 依存関係

- Luaスクリプト機能を備えたAsepriteが必要。Aseprite 1.3以降を推奨し、タイルマップ機能には同版以降が必要。ソースからビルドする場合はRust 1.89以降が必要。配布バイナリの利用にPythonやNode.jsの追加導入は不要とREADMEは説明している。

## 実行条件

- MCP over stdio。配布バイナリはLinux x86-64・ARM64、macOS Apple Silicon・Intel、Windows x86-64向け。作者はLinux x86-64でAsepriteを使って開発・テストしたと記載。macOS・WindowsのCIはAsepriteなしで実施され、両OSでのAsepriteを使った実運用は未検証。Asepriteは別途用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Lua対応のAsepriteをインストールする。2. READMEのReleasesからOSに合うバイナリを取得し、同じリリースのSHA256SUMSと照合して配置する。3. サーバーの実行ファイルに --check を付けてAsepriteとLuaの検出を確認する。4. MCPクライアントに実行ファイルの絶対パスを登録する。自動検出できない場合は ASEPRITE_PATH にAsepriteのパスを設定する。5. 例として32×32ピクセルの騎士を描き、6フレームの待機アニメーションとコンタクトシートを作るよう依頼する。

## 変更履歴

- 2026-12-25: 初回登録

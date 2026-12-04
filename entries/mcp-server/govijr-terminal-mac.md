---
name: "terminal-mac"
genre: "mcp-server"
url: "https://github.com/govijr/terminal-mac"
flags: ["unverified"]
risk_notes: "投稿は表示端末をKittyまたはiTerm2としているが、READMEにはGhosttyも対応とあり、他の端末ではネイティブVMウィンドウを使うと記載されている。投稿の「デフォルトネットワークでホストやLANにアクセスできる」という条件は添付READMEでは確認できない。READMEはライブゲストでの受け入れ確認が未完了とも記載している。"
repo: "govijr/terminal-mac"
stars: 3048
forks: 219
open_issues: 10
size_kb: 89
language: "Swift"
created: "2026-11-03"
updated: "2026-11-27"
archived: false
license: "MIT"
commits_30d: 32
commits_90d: 42
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Ryrenz/status/2120684197438201964"]
fetched_at: "2026-12-04T21:18:02.951870+00:00"
---

# terminal-mac

## 出来ること

- Apple Virtualizationで実macOSのゲストを動かし、ターミナルから画面を見て操作するツール。MCPサーバーはスクリーンショット、クリック、ドラッグ、スクロール、文字入力、キー入力、状態確認の機能を提供する。READMEによると、操作対象はゲスト内のヘルパーで、ホスト側のポインターやクリップボードは操作しない。

## 目的・背景

- エージェント用に、ホストのアプリやサインイン状態を引き継がない独立したmacOS環境を用意する。ゲストは独自のアプリ、ファイル、アカウント、権限を持つ。VMはホストのCPU、メモリー、ストレージを消費する。

## 依存関係

- 初回起動時はAppleからmacOSをダウンロードするためのインターネット接続、または互換性のある既存のIPSWが必要。画面をターミナル内に表示するにはGhostty、KittyまたはiTerm2を使用する。その他の端末ではネイティブVMウィンドウとエージェントCLIを利用できる。

## 実行条件

- Apple silicon搭載MacとmacOS 14以降が必要。事前ビルド版の利用に開発ツールは不要。初回はゲストのmacOSセットアップとユーザー作成が必要で、ゲスト内ヘルパーに画面収録とアクセシビリティの権限を付与する。配布版は自己署名でAppleの公証を受けておらず、クリーンなMacでのライブ受け入れ確認は未完了とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストーラーを実行して導入し、対話型ターミナルで `terminal-mac` または `terminal-mac up` を起動する。初回は仮想Macのセットアップを完了し、ゲスト内で `TerminalMacGuest.app` を開いて必要な権限を付与する。エージェント連携には `terminal-mac mcp --config` の出力をMCPクライアント設定に追加する。

## 変更履歴

- 2026-12-04: 初回登録

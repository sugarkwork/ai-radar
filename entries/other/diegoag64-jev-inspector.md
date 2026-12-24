---
name: "Jev Inspector"
genre: "other"
url: "https://github.com/diegoag64/jev-inspector"
flags: ["unverified"]
risk_notes: "実験的プロジェクトで、READMEは変更や粗さがあり得るとしている。Linuxは未テスト。デモは合成データを使用し、実際のキャプチャ本文にはフィールド名のマスキング後もアプリケーションデータが含まれる場合がある。"
repo: "diegoag64/jev-inspector"
stars: 4
forks: 0
open_issues: 0
size_kb: 2376
language: "Rust"
created: "2026-11-14"
updated: "2026-11-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 37
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123046207379427737"]
fetched_at: "2026-12-24T06:25:23.493898+00:00"
---

# Jev Inspector

## 出来ること

- ローカルリレーを通るTypeSafe API通信をデスクトップ画面で確認できる。通信一覧の検索・フィルター、Jevの回答と確率、リクエスト／レスポンス、質問と選択肢の図、基準交換とのdiff、モデル価格に基づく推定コストを表示する。セッションやCSV等にエクスポートでき、保存したセッションはオフラインで開ける。

## 目的・背景

- アプリのUIを変更せず、バックエンドのTypeSafe API通信とJevの回答を確認するためのRust製ツール。READMEによると、jev-bridgeがバックエンドのリクエストを上流へ転送し、jev-inspectorが別のローカルAPIから記録を読む。両方ともloopbackのみで待ち受け、インスペクターを閉じても通信は中断しないと説明されている。

## 依存関係

- README記載のローカルデモ実行にはGit、Python 3.11.4以降、rustup経由のRustが必要。macOSではXcode Command Line Tools、WindowsではC++によるデスクトップ開発とWindows SDKを含むVisual Studio Build Toolsが必要。

## 実行条件

- デモは `python3 dev.py demo`（Windowsでは `python`）で起動する。起動処理が固定されたRuneソースを準備し、バイナリをビルドしてモックAPIとリレーを開始する。デモは合成リクエストを送り、APIキー不要でTypeSafeには接続しない。自分のバックエンドを接続する場合は、Rune準備後にjev-bridgeとjev-inspectorを別々のターミナルで起動し、バックエンドの接続先を設定する。既存のAPIキーはバックエンド側に保持され、リレーが上流へ転送するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式リポジトリをcloneしてディレクトリへ移動する。2. `python3 dev.py demo` を実行する（Windowsは `python dev.py demo`）。初回ビルドには数分かかる場合がある。自分のバックエンドを調べる場合は、`python3 tools/prepare_rune.py` の後、README記載のjev-bridgeとjev-inspectorの起動手順を使う。実キャプチャのエクスポートを共有する前に内容を確認する。

## 変更履歴

- 2026-12-24: 初回登録

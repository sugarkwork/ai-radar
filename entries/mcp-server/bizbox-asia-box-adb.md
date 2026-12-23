---
name: "box-adb"
genre: "mcp-server"
url: "https://github.com/bizbox-asia/box-adb"
repo: "bizbox-asia/box-adb"
license: "Apache-2.0"
stars: 101
language: "Rust"
created: "2026-12-20"
updated: "2026-12-22"
forks: 31
open_issues: 19
commits_30d: 34
commit_cadence: "daily"
commits_90d: 34
size_kb: 71649
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度比較は2026-12-21のGalaxy Z Fold 3（Android 15）とPixel 5（Android 14）での作者報告。README自身がadbのプロセス起動とbox-adbの常駐セッションを比較する不公平さを明記しており、他環境での性能や実用上の効果は未確認。ソースコードは未公開と投稿者が述べている。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135357997224435982"]
fetched_at: "2026-12-23T01:31:00.615122+00:00"
---

# box-adb

## 出来ること

- Rust製ADBクライアントとAndroid端末自動化ツールキット。Rustライブラリ、ホストCLI、AIエージェント向け30ツールのMCPサーバー、画面ミラーを提供するとREADMEにある。READMEはUIツリーの取得、UI要素による検索・タップ、スワイプ、長押し、テキスト入力、スクリーンショット、ファイル転送、アプリ管理、ログ取得、Wi-Fiペアリングを機能として挙げている。性能値は作者側のベンチマーク報告であり、独立実測ではない。

## 目的・背景

- ADBコマンドごとのプロセス起動待ちを減らし、Android端末を繰り返し操作する用途を想定。READMEによると、標準ADBプロトコルを利用し、既に動作しているADBサーバー（127.0.0.1:5037）と通信するため、ADBデーモンを置き換えない。

## 依存関係

- READMEでは標準ADBサーバーへの接続を記載。ADBサーバーの導入・起動条件や、各機能の追加依存関係はここに提示された資料だけでは確認できない。

## 実行条件

- READMEはmacOS、Linux、WindowsのホストとAndroid端末を対象として記載。端末操作にはAndroid端末とUSBデバッグ有効化が必要とクイックスタートにある。作者のベンチマーク対象はGalaxy Z Fold 3（Android 15）とPixel 5（Android 14）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEには日本語版READMEへのリンクがあるが、これは機能としての日本語入力対応を示す根拠ではない。テキスト入力機能の日本語対応は提示されたREADME本文から確認できない。（出典: https://github.com/bizbox-asia/box-adb）

## 最短手順

- README記載のmacOS/Linux手順: `curl -fsSL https://raw.githubusercontent.com/bizbox-asia/box-adb/main/install.sh | sh`。Windows PowerShell手順: `irm https://raw.githubusercontent.com/bizbox-asia/box-adb/main/install.ps1 | iex`。インストール後、MCPサーバーは `box-adb mcp` で起動するとREADMEにある。これらは資料に記載された手順であり、この環境では実行していない。

## 変更履歴

- 2026-12-23: 初回登録

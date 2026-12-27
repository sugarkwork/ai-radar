---
name: "WeftCut"
genre: "mcp-server"
url: "https://github.com/WeftCut/WeftCut"
repo: "WeftCut/WeftCut"
license: "MIT"
stars: 856
language: "TypeScript"
created: "2026-05-22"
updated: "2026-12-27"
forks: 112
open_issues: 28
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 70478
archived: false
flags: ["unverified"]
risk_notes: "READMEはv1.0.0前の開発中と説明しています。README後半が入力で途中までのため、依存関係など未提示部分は確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2137050346203820299"]
fetched_at: "2026-12-27T12:39:03.157511+00:00"
---

# WeftCut

## 出来ること

- 動画編集ソフト上のプロジェクトを、ローカルMCPサーバー経由でエージェントから編集できます。READMEはトリミング、キーフレーム、字幕、音声ミキシング、書き出しなどを挙げています。手動編集にも対応すると説明されています。

## 目的・背景

- READMEによると、エージェントの編集を開いているプロジェクトのタイムラインに反映し、変更の確認や取り消しをできるようにする動画エディターです。AIモデルは同梱されず、利用者が既存のエージェントを接続します。

## 依存関係

- READMEの提示範囲では、アプリの技術スタックとしてElectron 44、TypeScript 7、Node 24、React 19などが記載されています。依存関係の全容は入力されたREADME本文の範囲では確認できません。

## 実行条件

- README記載のリリース対応環境は、Windows 10/11 x64、macOS 13以降のApple silicon、glibc 2.28以降のx86_64 Linuxです。対象外の環境ではソースからビルドする案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、macOSでは `brew install --cask weftcut`、それ以外では最新リリースからインストーラーを取得してインストール。次に Settings → Agent から「Copy setup prompt」を選び、プロンプトをエージェントに貼り付けて接続します。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "回环 · Loop"
genre: "agent-framework"
url: "https://github.com/gouzikit/loop"
repo: "gouzikit/loop"
stars: 62
forks: 4
open_issues: 2
size_kb: 21206
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/fanfankp/status/2135738065385578501"]
fetched_at: "2026-12-23T22:26:40.835559+00:00"
---

# 回环 · Loop

## 出来ること

- 作者の説明では、Claude Code、Codex、Antigravity、DeepSeek、GLM、Kimiなどを利用するWindows向け作業台。Codeで対話編集とファイル・ターン単位の復元、Flowでコピー上の並列作業、行単位の批評、承認後の合流ができる。音声・動画のノイズ除去、結合、サイズ変更、字幕追加や、手機ブラウザーからの進捗確認・承認も説明されている。

## 目的・背景

- 通常のフォルダーを対象に、AIによる変更の確認、差し戻し、並列作業を行いやすくする。作者は端末間の接続にAES-256-GCMを使用すると説明している。実装の安全性や効果は独立確認していない。

## 依存関係

- READMEによれば本体のnpm実行時依存はゼロ。WindowsのWebView2を利用する。API接続ではOpenCodeを初回利用時に取得する場合がある。音声・動画処理ではffmpeg、音声認識ではモデルや実行ライブラリを初回取得する。選択したAIサービスのログイン済みCLIまたはAPIキーが必要。

## 実行条件

- Windows 10/11 64ビット。ソース実行にはNode.js 22.12以降とGit for Windowsが必要。クラウドアカウントはローカルのCode/Flow利用には不要。コードはApache-2.0。名称・アイコンや一部の付属キャラクターには別の権利・条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ReleasesからLoop-Setup-<バージョン>.exeを取得し、現在のユーザー向けにインストールする。2. 「AI 账号」でログイン済みCLIを選ぶか、対応APIキーを設定する。3. 作業フォルダーまたは練習用フォルダーを選択する。4. 「まず変更せずにフォルダー内の説明を整理して」と依頼し、変更がある場合は差分を確認する。ソース実行はgit clone後、リポジトリに移動し、VPSC_DATAを別ディレクトリに設定してnode local/server.js --loop --openを実行する。

## 変更履歴

- 2026-12-23: 初回登録

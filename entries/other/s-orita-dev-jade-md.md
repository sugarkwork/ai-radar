---
name: "Jade"
genre: "other"
url: "https://github.com/s-orita-dev/jade-md"
repo: "s-orita-dev/jade-md"
license: "MIT"
stars: 10
language: "Rust"
created: "2026-12-06"
updated: "2026-12-27"
forks: 1
open_issues: 1
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 42704
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2137499633920385113"]
fetched_at: "2026-12-28T15:05:46.227193+00:00"
---

# Jade

## 出来ること

- 開いたフォルダ内のMarkdownファイルをノートとして直接扱う。ライブプレビュー、全文検索（タグ・タイトル・コード・ステータス・正規表現）、ノート間リンクとバックリンク、タグ、ステータスを備える。変数テンプレート付きコピー、パスワード等のマスキング、複数カーソル、分割表示、HTML/PDF出力、印刷にも対応するとREADMEに記載。

## 目的・背景

- READMEは、独自データベースを持たずMarkdownファイルを直接扱う設計として説明している。Git、VS Code、同期ツールから通常のファイルとして扱える。大規模フォルダでもノート一覧と検索を高速に保つ設計との説明があるが、速度の具体値はREADMEが参照する日本語の計測資料に委ねられており、ここでは独立に確認していない。

## 依存関係

- Mermaid図、数式、PDF出力、印刷にはWebView2 Runtimeを使用。READMEによればWindows 11に付属する。ソースからビルドする場合はRust stable（MSVC toolchain）、Visual Studio Build Tools（C++デスクトップ開発とWindows SDK）が必要。Node.jsはテストツール用。

## 実行条件

- Windows 11のみ対応し、READMEではWindows 11のみでテスト済みと説明。macOSとLinuxでは動作しない。アプリは英語と日本語に対応し、新規インストール時はWindowsの言語設定に応じて初期言語を選択、設定から変更できる。配布物はReleasesページのインストーラー（Jade-Setup-<version>.exe）またはZIP（Jade-<version>-win.zip）。未署名のため初回起動時にWindowsの警告が表示される場合がある。

対応言語: アプリUIは英語と日本語。新規インストール時はWindowsの言語設定に応じて初期言語を選び、設定から変更できる。（出典: https://github.com/s-orita-dev/jade-md）
日本語対応: アプリUIは日本語に対応。新規インストール時はWindowsが日本語なら日本語で起動し、設定から言語を変更可能。（出典: https://github.com/s-orita-dev/jade-md）

## 最短手順

- ReleasesからインストーラーまたはZIPを取得して起動し、最初の画面で「Open folder」を選んでノート用フォルダを指定する。Ctrl+Nでノートを作成し、Ctrl+Sで保存する。

## 変更履歴

- 2026-12-28: 初回登録

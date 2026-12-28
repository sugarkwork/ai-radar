---
name: "MyGo Store"
genre: "other"
url: "https://github.com/tk103331/mygo-store"
repo: "tk103331/mygo-store"
license: "MIT"
stars: 52
language: "Go"
created: "2026-11-09"
updated: "2026-12-28"
forks: 4
open_issues: 4
commits_30d: 26
commit_cadence: "daily"
commits_90d: 66
size_kb: 33260
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137463984026701846"]
fetched_at: "2026-12-28T15:35:32.153718+00:00"
---

# MyGo Store

## 出来ること

- MyGoのアプリ一覧をカテゴリやプラットフォームで検索でき、インストール済みアプリも一覧に表示します。アプリの詳細表示、取得、ダウンロード履歴やお気に入りの管理、アプリ本体の自動更新、カタログ同期に対応します。取得時はOSとCPUアーキテクチャに合うGitHub Releasesのインストーラーを選び、インストーラーを自動実行しません。

## 目的・背景

- MyGoで作られたアプリをまとめて閲覧・取得する、macOS・Windows・Linux向けのネイティブアプリマーケットです。READMEではAwesome MyGoのショーケースを閲覧元として説明しています。

## 依存関係

- Go 1.27以降が必要です。READMEによると、UIツールキットを含むその他の依存関係はGo依存関係として含まれています。

## 実行条件

- macOS 12以降（Apple silicon・Intel）、Windows 10/11（x64・ARM64）、Linux（x64・ARM64）に対応します。LinuxではGTK 3が必要です。開発実行は `go tool mygo dev` または `go run .`。macOSは初回起動時にGatekeeperの許可が必要な場合があり、Windowsインストーラーは未署名のためSmartScreenの警告が出る場合があります。

対応言語: アプリのインターフェース、概要、説明文は英語・簡体字中国語・繁体字中国語・日本語・韓国語に対応。System設定ではシステム言語に従う。（出典: https://github.com/tk103331/mygo-store）
日本語対応: アプリのUI、概要、説明文に日本語を選択できます。System設定を選んだ場合はシステム言語に従います。（出典: https://github.com/tk103331/mygo-store）

## 最短手順

- READMEのReleasesページから自分のOSに合う配布物を取得します。macOSはDMGを開いてアプリケーションへドラッグ、Windowsは該当するセットアップEXE、LinuxはDEB・TAR.GZまたはインストールスクリプトを使います。開発実行はリポジトリで `go tool mygo dev` を実行します。

## 変更履歴

- 2026-12-28: 初回登録

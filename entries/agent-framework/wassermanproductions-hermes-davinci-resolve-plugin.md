---
name: "Hermes DaVinci Resolve Plugin"
genre: "agent-framework"
url: "https://github.com/wassermanproductions/hermes-davinci-resolve-plugin"
repo: "wassermanproductions/hermes-davinci-resolve-plugin"
license: "MIT"
stars: 44
language: "Python"
created: "2026-05-19"
updated: "2026-07-15"
forks: 6
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 30
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138485385965547806"]
fetched_at: "2026-12-31T18:52:18.985902+00:00"
---

# Hermes DaVinci Resolve Plugin

## 出来ること

- DaVinci Resolve Studioでは、Hermesからアクティブなプロジェクトの確認、メディアの取り込み、タイムライン作成・編集、マーカー追加、レンダー設定と進捗確認を行う機能がREADMEに記載されています。無料版ではメディアフォルダーのスキャン、FCPXMLタイムラインとマーカーCSVの生成に対応し、生成ファイルはResolveの画面から利用者が読み込みます。

## 目的・背景

- READMEでは、無料版でもインポート可能な交換ファイルを通じて編集作業に使えるようにし、StudioではResolveのPythonスクリプトAPIによる直接操作を提供する設計と説明されています。編集内容の選択や構成はHermesがユーザーの指示と素材に基づいて行い、プラグイン自体は創作上の編集判断を行わないとしています。

## 依存関係

- Hermes Agentのローカルプラグイン機能と、ローカル環境にインストールされたDaVinci ResolveまたはDaVinci Resolve Studioが必要です。Python環境からプラグインのファイルをimportできることも要件です。Studioのライブ操作にはResolveのスクリプトモジュールが必要です。

## 実行条件

- README記載の対応OSはmacOSです。Studioのライブ操作ではResolve Studioを起動し、プロジェクト変更を伴うツールではプロジェクトを開いておく必要があります。Resolveの設定で「External scripting using: Local」を許可し、スクリプトモジュールが標準のBlackmagicの場所またはRESOLVE_SCRIPT_API経由で利用できる必要があります。無料版ではライブ操作を前提とせず、FCPXMLやCSVを生成してResolveのUIから読み込みます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリを`~/.hermes/plugins/davinci-resolve`へcloneし、`hermes plugins enable davinci-resolve`で有効化、Hermesを再起動して`hermes plugins list`で確認する流れです。Studioでは`resolve_capabilities`、`resolve_launch`、`resolve_probe`で状態を確認し、`studio_live_control`の場合に編集操作へ進みます。無料版では`free_interchange`を確認してFCPXMLまたはCSVを生成し、Resolveの「File > Import > Timeline > Import AAF, EDL, XML...」から利用者が読み込みます。Studioの変更系ツールは既定でdry-runです。実変更には`dry_run=false`と`confirm=true`が必要とREADMEにあります。

## 変更履歴

- 2026-12-31: 初回登録

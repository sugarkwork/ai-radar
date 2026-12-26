---
name: "GetFoss"
genre: "link-service"
url: "https://github.com/nitheeshdr/getfoss"
repo: "nitheeshdr/getfoss"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿にあるAndroidアプリからのダウンロード・更新機能は、READMEで具体的に確認できない。READMEではモバイルアプリの起動方法は案内されているが、その機能は未確認。"
stars: 1206
forks: 69
open_issues: 20
size_kb: 3701
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-26"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132454567405322505"]
fetched_at: "2026-12-26T16:50:57.040950+00:00"
---

# GetFoss

## 出来ること

- READMEによると、Android、iOS、Windows、macOS、Linux、Web向けのオープンソースアプリを検索・閲覧できる。各アプリのページから、開発者がGitHub Releasesで公開したファイルへ直接移動する。READMEやリポジトリからアイコン・スクリーンショットを表示し、対応するパッケージのインストールコマンドも掲載する。

## 目的・背景

- READMEでは、GitHub上の公開リポジトリ、リリース、READMEなどをまとめ、プラットフォーム別にアプリを見つけやすくするサービスと説明している。配布ファイルはGetFoss側でホストせず、開発者のリリースへリンクする。

## 依存関係

- README記載の構成はNext.jsとTypeScript。カタログの定期取り込みはGitHub Actionsで行い、サイトはカタログJSONを読み込む。READMEでは、カタログ外の一部検索・情報取得にecosyste.ms API、README・アイコン・スクリーンショット取得にraw.githubusercontent.comを使うとしている。

## 実行条件

- READMEのQuick startではNode.js 20以上とnpmが必要。ローカル起動前に環境設定ファイルを用意し、npm run devでWebアプリを起動する。npm run mobileはモバイルアプリ向けコマンドとして記載され、Expo Goまたはシミュレーターを利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、ディレクトリへ移動してnpm installを実行する。apps/web/.env.exampleをapps/web/.env.localへコピーし、npm run devで起動する。READMEでは同梱カタログにより、起動直後からサイトを利用できるとしている。

## 変更履歴

- 2026-12-26: 初回登録

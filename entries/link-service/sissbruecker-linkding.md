---
name: "linkding"
genre: "link-service"
url: "https://github.com/sissbruecker/linkding"
repo: "sissbruecker/linkding"
license: "MIT"
stars: 11549
language: "Python"
created: "2019-06-28"
updated: "2026-12-14"
forks: 746
open_issues: 291
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 6476
archived: false
flags: ["unverified"]
risk_notes: "READMEには一般利用者向けのインストール手順はなく、公式インストール文書へのリンクが案内されている。下記の手順は開発環境向け。製品の実用性や動作は独立検証していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135196877671092659"]
fetched_at: "2026-12-22T06:26:29.689198+00:00"
---

# linkding

## 出来ること

- 自分でホストするブックマーク管理ツール。タグ整理、Markdownメモ、「あとで読む」、他ユーザーやゲストとの共有、ブックマーク先のタイトル・説明・アイコンの自動取得、ウェブページのローカルHTMLまたはInternet Archiveへの自動保存、Netscape HTML形式でのインポート・エクスポートに対応するとREADMEに記載。PWA、Firefox・Chrome拡張、ブックマークレット、OIDCまたは認証プロキシによるSSO、REST API、管理パネルも案内されている。

## 目的・背景

- READMEでは、最小限で高速、Dockerでセットアップしやすいセルフホスト型ブックマーク管理ツールとして紹介されている。

## 依存関係

- 開発環境の前提としてREADMEにPython 3.15、uv、Node.jsが記載されている。一般利用時の依存関係はREADMEから確認できない。

## 実行条件

- READMEにある開発セットアップは、リポジトリで `make init` を実行してuv仮想環境の作成、NPM依存関係の導入、初期データベースのマイグレーションを行う。続いて `uv run manage.py createsuperuser --username=joe --email=joe@example.com` でユーザーを作成し、`make frontend` でフロントエンドをビルド、`make serve` でDjango開発サーバーを起動する。これは開発用手順であり、一般利用向けの導入手順はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発環境では `make init`、ユーザー作成コマンド、`make frontend`、`make serve` の順に実行する。一般利用向けにはREADMEが公式インストール文書（https://linkding.link/installation）を案内しているが、その手順本文は今回の確認資料に含まれていない。

## 変更履歴

- 2026-12-22: 初回登録

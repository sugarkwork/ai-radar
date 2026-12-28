---
name: "Muse YouTube Connector"
genre: "mcp-server"
url: "https://github.com/amir-usman/muse-youtube-connector"
repo: "amir-usman/muse-youtube-connector"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 37
archived: false
flags: ["unverified"]
risk_notes: "記載された機能・安全設計・APIクォータはREADME上の説明で、独立した実機検証は未実施。Google CloudのOAuth設定とMuseの安全な接続フローが必要。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:34:12.330428+00:00"
---

# Muse YouTube Connector

## 出来ること

- READMEによると、YouTube Data API v3、YouTube Analytics API、YouTube Reporting APIを通じて、自分のチャンネルの情報・統計、動画のアップロードと予約、サムネイル、コメント、プレイリスト、チャンネルセクション、ブランディング用透かし、チャンネル設定、分析レポート、Reporting APIのCSVジョブを操作できる。Muse向けに構成され、単体のPython CLIとしても利用可能。書き込みは既定でdry-runとなり、実際の変更には--executeを指定する。

## 目的・背景

- READMEは、自分のYouTubeチャンネルをMuseまたは単体CLIから管理するための接続ツールと説明している。1つのOAuthトークンは1チャンネルに結び付くため、複数チャンネルはチャンネルごとの認証情報を登録する構成。

## 依存関係

- README記載の要件はPython 3.9以上で、追加パッケージのインストールは不要。Google CloudプロジェクトでYouTube Data API v3、YouTube Analytics API、YouTube Reporting APIを有効化し、OAuthクライアントを用意する必要がある。

## 実行条件

- READMEの手順では、Google Cloud OAuthクライアントを作成し、指定のMuse OAuthコールバックURLを設定してからMuseの接続フローで認証する。単体利用では必要な5スコープのOAuthアクセストークンを取得し、YOUTUBE_ACCESS_TOKEN環境変数に設定する。チャンネル設定後、python3 bin/youtube.py doctorおよびchannel-infoで確認する手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) リポジトリを取得してディレクトリへ移動、2) Google Cloudで3つのYouTube APIを有効化し、ガイドに従ってOAuthクライアントを作成、3) Museの安全な接続ページでClient IDとClient Secretを入力して対象チャンネルを選択、4) python3 bin/youtube.py setupを実行、5) doctorとchannel-infoで確認する。単体CLI利用ではOAuthアクセストークンを環境変数YOUTUBE_ACCESS_TOKENに設定する。アップロード等の書き込みはまずdry-runで計画を確認し、実行時のみ--executeを付ける。

## 変更履歴

- 2026-12-28: 初回登録

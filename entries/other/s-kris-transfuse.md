---
name: "Transfuse"
genre: "other"
url: "https://github.com/s-kris/transfuse"
repo: "s-kris/transfuse"
license: "MIT"
stars: 790
language: "Python"
created: "2026-12-29"
updated: "2027-01-01"
forks: 52
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9001
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はTransfuseを「2 MB」と紹介するが、公式READMEの比較表はアプリサイズを「2.43 MB」と記載。 READMEはv0.1.0を2026年12月公開とし、Blood言語が初期開発段階のため不具合の可能性があると説明している。Windows・Linux版はbeta。リクエスト、トークン、パスワードは平文ファイルとして保存される。投稿にある「2 MB」はREADMEの記載「2.43 MB」と異なる。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2138775962582233525"]
fetched_at: "2027-01-01T14:55:23.312578+00:00"
---

# Transfuse

## 出来ること

- Postman・Brunoコレクション、OpenAPI/Swaggerファイル、curlコマンドを取り込み、HTTPリクエスト、GraphQL、gRPC、WebSocket、イベントストリームを扱う。JSON応答の整形、応答チェック、Postman形式スクリプト、フォルダー単位の実行、CSV/JSON入力、CLI実行、モックサーバー、MCP経由での保存済みリクエスト送信にも対応するとREADMEに記載。

## 目的・背景

- READMEは、アカウントなしでコレクションを保存できるAPIクライアントとして紹介している。アプリは新しく、v0.1.0は2026年12月公開。

## 依存関係

- アプリ本体はBloodで記述。送信するリクエストにはシステム側のcurlを使い、WebSocketと暗号化gRPC接続にはシステムの別コンポーネントを使うとREADMEに記載。Blood独自の暗号化は使わない。

## 実行条件

- macOS 15以降（Apple silicon。Intelはbeta）、Windows 10/11 x64（beta）、Linux x64（Ubuntu 24.04、Debian 13以降、またはglibc 2.38以降）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Mac/LinuxではREADME記載の `curl -fsSL https://transfuseapp.com/install.sh | sh`、WindowsではPowerShellで `irm https://transfuseapp.com/install.ps1 | iex` を実行してインストールする。READMEはWebサイトまたはGitHub Releasesからの入手方法も案内している。

## 変更履歴

- 2027-01-01: 初回登録

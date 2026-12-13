---
name: "Google Workspace for Hermes"
genre: "other"
url: "https://github.com/francoleff/Hermes-x-Google"
repo: "francoleff/Hermes-x-Google"
license: "MIT"
stars: 16
language: "Python"
created: "2026-11-07"
updated: "2026-11-09"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 28
size_kb: 112401
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、RSVPはGoogleアカウントで未実行、サイドバー操作はHermes Desktop上で未実行です。作者が記載したテスト・実アカウント確認の範囲はREADME記載のとおりで、独立検証ではありません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121453100183523426"]
fetched_at: "2026-12-13T13:33:02.785499+00:00"
---

# Google Workspace for Hermes

## 出来ること

- READMEでは、Gmail、Calendar、Drive、Docs、Sheets、Contactsのサイドバーと、Gmail・Calendar・Driveをまたぐ検索を説明しています。Hermesから同じサービス群を操作する40個のツールも記載されています。添付・ダウンロードなど未実装の機能もREADMEに列挙されています。

## 目的・背景

- HermesからGoogle Workspaceの複数サービスを一か所で検索・操作し、会議準備などサービス横断のタスクを行うためのプラグインです。変更操作には承認が必要で、読み取り・検索・下書き・取り消し可能なラベル変更は確認なしで行うとREADMEは説明しています。

## 依存関係

- README記載の要件はHermes Agent v0.22.3以降、Hermes Desktop、Python 3.13（テストスイート用）、Googleアカウントです。Google CloudでOAuthクライアントを作成し、Gmail API、Google Calendar API、Google Drive API、Google Docs API、Google Sheets API、People APIを有効化する手順があります。

## 実行条件

- Google OAuthクライアントのIDとシークレットをプロファイルの環境ファイル（既定は ~/.hermes/.env）に設定し、プラグインをインストールして有効化します。Hermes DesktopのCapabilities → PluginsからRescanするか再起動し、端末で `hermes auth add google-workspace:google` を実行してサインインします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Google Cloud Consoleでプロジェクトを選び、README記載の6つのAPIを有効化します。OAuth同意画面を設定し、Desktop appクライアントを作成します。2. クライアントIDとシークレットを `$HERMES_HOME/.env` に `GOOGLE_WORKSPACE_CLIENT_ID` と `GOOGLE_WORKSPACE_CLIENT_SECRET` として設定します。3. カタログ名またはGit URLから `hermes plugins install <catalog-name-or-git-url>` で導入し、`hermes plugins enable google-workspace` で有効化します。4. Hermes Desktopでプラグインを再スキャンし、端末で `hermes auth add google-workspace:google` を実行します。

## 変更履歴

- 2026-12-13: 初回登録

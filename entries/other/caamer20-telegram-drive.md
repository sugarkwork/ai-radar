---
name: "Telegram Drive"
genre: "other"
url: "https://github.com/caamer20/Telegram-Drive"
repo: "caamer20/Telegram-Drive"
license: "GPL-3.0"
stars: 6356
language: "Rust"
created: "2026-01-23"
updated: "2026-12-22"
forks: 938
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 159740
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は単一ファイルの最大サイズを2GBとしている。READMEでは、Telegram Driveのオブジェクト上限は2,000,000,000 bytesとしつつ、Desktop 4.6.0以降はTDMP1分割により大きな手動アップロードが可能で、以前のビルドとFolder Syncにはファイルごとの上限が残ると説明している。 投稿文の単一ファイル2GB上限は現行READMEの説明と異なるため訂正。現行デスクトップのTDMP1分割は手動アップロード向けで、Folder Sync等には個別ファイル上限が残る。投稿文にある「第三者サーバーを経由しない」はREADMEの「独立したファイル保存・中継サービスを運営しない」と整合するが、通信経路全般についての独立検証はない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130468471293325577"]
fetched_at: "2026-12-28T21:32:45.578529+00:00"
---

# Telegram Drive

## 出来ること

- READMEでは、TelegramのSaved Messagesを個人用の保存場所として表示し、選択したTelegramチャンネルをフォルダーとして扱う。ファイルやフォルダーの転送、整理、検索、プレビュー、音声再生、動画ストリーミングに加え、デスクトップ版にはFolder Sync、ローカルREST API、WebDAVなどが記載されている。対応プラットフォームはWindows、macOS（Intel・Apple Silicon）、Linux、Android、Google TV。

## 目的・背景

- Telegram内に保存したファイルを、デスクトップ型のワークスペースとして扱うプロジェクト。READMEによると、アプリは利用者のTelegramアカウントで接続し、独立したファイル保存・中継サービスを運営しない。重要ファイルにはTelegram外のバックアップも推奨している。

## 依存関係

- TelegramのMTProto APIを利用する。Telegramの仕様により、利用者がmy.telegram.orgでアプリを作成してAPI IDとAPI hashを取得し、アプリ内に入力する必要がある。共有認証情報は提供しないとREADMEに記載。

## 実行条件

- README記載の配布対象はWindows、macOS Intel/Apple Silicon、Linux、Android、Google TV。Androidの配布APKはAndroid 7.0以降。デスクトップ版のAPI接続には利用者自身のTelegram API ID/API hashが必要。現行デスクトップではTDMP1分割を使った大容量の手動アップロードが記載されている一方、Folder Syncと以前のビルドにはファイルごとの上限が残る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. my.telegram.orgにサインインしてAPI development toolsを開く。
2. Telegramアプリを作成し、API IDとAPI hashを取得する。
3. Telegram Driveをインストールして起動し、認証情報をローカルで入力する。
4. 電話番号とTelegramから届くコードでログインする。デスクトップではQRコードも利用可能。要求された場合はTelegramのクラウドパスワードを入力する。
5. Saved Messagesを開くか、フォルダーとして使うTelegramチャンネルを選択または作成する。

## 変更履歴

- 2026-12-28: 初回登録

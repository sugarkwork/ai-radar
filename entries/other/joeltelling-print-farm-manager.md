---
name: "Print Farm Manager"
genre: "other"
url: "https://github.com/joeltelling/print-farm-manager"
repo: "joeltelling/print-farm-manager"
license: "MIT"
stars: 237
language: "JavaScript"
created: "2026-03-30"
updated: "2026-12-24"
forks: 83
open_issues: 63
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 1307
archived: false
flags: ["unverified"]
risk_notes: "組み込み認証はなく、READMEは信頼できるローカルネットワーク内での利用を指定している。インターネットに公開すると、到達可能なクライアントにプリンターAPIキーが配信されると記載。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2133699252790689813"]
fetched_at: "2026-12-24T21:25:47.126012+00:00"
---

# Print Farm Manager

## 出来ること

- 複数ブランドの3Dプリンターをまとめて管理するセルフホスト型Webアプリ。READMEでは、プリンターの状態・進捗・残り時間の表示、プロジェクトとパーツに登録したG-codeのアイドル機への自動割り当て、印刷完了後に次のジョブを送る前の作業者確認、CSVによる一括登録、TV向けダッシュボード、設定とジョブ履歴のバックアップ・復元を説明している。対応機種の記載はPrusaLink対応機、Elegoo Centauri Carbon／Carbon 2、Bambu Lab X1C／P1Sなど、Klipper、OctoPrint。対応範囲はREADME記載による。

## 目的・背景

- READMEは、USBでの手動ジョブ配布を中央管理と自動割り当てに置き換え、専用マシン上で24時間稼働させる用途を掲げている。クラウド、サブスクリプション、ベンダーロックインを必要としないと作者が説明している。

## 依存関係

- バックエンドはNode.jsとExpress、better-sqlite3／SQLite、各プリンタープロトコル用のaxios・mqtt・basic-ftp・sdcpなど。フロントエンドはReact 18、React Router v6、Vite。READMEではSQLiteは組み込みで、別のDBサーバーは不要としている。

## 実行条件

- README記載の開発環境はNode.js 22 LTS。WindowsではNode.js 24以降でネイティブSQLite依存関係のコンパイルに既知の問題があると記載。Dockerでの導入も案内され、公開イメージはlinux/amd64とlinux/arm64向けと説明されている。アプリに組み込み認証はなく、信頼できるローカルネットワーク内での利用が前提。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker導入では、README記載のCompose設定に`ghcr.io/joeltelling/print-farm-manager:latest`、ポート3000、`/app/server/data`と`/app/server/gcode`のボリュームを設定し、`docker compose up -d`を実行する。ソースからの開発起動は、リポジトリをclone後にルートと`client`でそれぞれ`npm install`し、ルートで`npm run build`、`npm run dev`を実行する。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "muse-icloud-calendar"
genre: "mcp-server"
url: "https://github.com/zubivan/muse-icloud-calendar"
repo: "zubivan/muse-icloud-calendar"
license: "Apache-2.0"
stars: 1
language: "Python"
created: "2026-10-24"
updated: "2026-11-07"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 99
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:34:37.402036+00:00"
---

# muse-icloud-calendar

## 出来ること

- MuseからiCloud CalendarをCalDAV経由で操作するコネクター。カレンダー一覧、予定の取得・検索・作成・更新・削除に対応するとREADMEに記載。出力はJSON。繰り返し予定は一部ルールを指定期間内に展開する。

## 目的・背景

- READMEによると、Apple Calendarを予定の正本として保ちつつ、MuseからiCloud Calendarに接続する。認証にはApple Accountのアプリ用パスワードを使い、実際のApple Accountパスワードは入力しない手順を案内している。

## 依存関係

- READMEでは、iCalendarパーサーを含む単一ファイル構成で、Python標準ライブラリのみを使用すると説明している。

## 実行条件

- README記載の配置先は `~/workspace/custom-connectors/custom.icloud-calendar/`。Apple Accountで2ファクタ認証を有効にし、アプリ用パスワードを作成する必要がある。Muse側では `api_key`、`custom_header:Authorization`、接続先 `caldav.icloud.com` を登録する手順。アカウントのパーティションホストへの接続が拒否された場合は、そのホスト用の接続登録も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Museに `github.com/zubivan/muse-icloud-calendar` のインストールを依頼し、Museの案内に沿ってアプリ用パスワードを作成する。`setup.html` または端末上で認証ヘッダー値を作成し、チャットではなくMuseのセキュアフォームに登録する。その後 `icloud-calendar calendars` で確認する。これはREADMEに記載された手順であり、実アカウントでの動作や再現性は独立確認していない。READMEはメール・連絡先・カレンダーへのアクセス範囲、予定以外のタスク等には非対応であること、未対応の繰り返しルールは展開されないことも記載している。

## 変更履歴

- 2026-12-28: 初回登録

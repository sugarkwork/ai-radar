---
name: "OpenHawk"
genre: "other"
url: "https://github.com/every-app/openhawk"
flags: ["unverified"]
risk_notes: "料金はREADME記載の推定値で、独立した実測ではありません。比較条件や実際の利用料金は環境により異なる可能性があります。"
repo: "every-app/openhawk"
stars: 637
forks: 44
open_issues: 7
size_kb: 3108
language: "TypeScript"
created: "2026-12-28"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/RoundtableSpace/status/2137975687705493689"]
fetched_at: "2026-12-31T10:07:08.436931+00:00"
---

# OpenHawk

## 出来ること

- READMEでは、PostHog SDKとの互換性を掲げ、ページビュー、クリックやカスタムイベント、セッション録画、エラー追跡、ダッシュボード、SQL風のHawkQLなどを対応機能として列挙しています。機能の記載は作者による説明で、ここでは独立動作確認をしていません。

## 目的・背景

- READMEは、イベントデータを低コストストレージに置き、利用者自身のCloudflareアカウント内で運用するPostHog代替として説明しています。月500万イベント時のOpenHawk料金を14ドル、PostHog Cloudを733ドルとする比較は、README上の推定値です。

## 依存関係

- READMEのEveryApp経由の導入手順では、EveryApp CLIを使い、Cloudflareアカウント内にアプリをホストします。READMEはEveryAppを使わないセルフホスト方法も案内していますが、この資料だけでは各方法の依存関係の全容は確認できません。

## 実行条件

- READMEはCloudflareアカウントでの運用を案内しています。OS、必要なランタイムのバージョン、各ホスティング方法の詳細な実行条件は、提示されたREADME本文からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のEveryApp経由の手順は、`npm install -g everyapp`、`everyapp setup --domain apps.yourcompany.com`、`everyapp install https://github.com/every-app/openhawk` の順です。PostHogから切り替える場合は、OpenHawkダッシュボードで取得したトークンとアドレスに初期化設定の2行を変更する手順が示されています。

## 変更履歴

- 2026-12-31: 初回登録

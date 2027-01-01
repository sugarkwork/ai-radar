---
name: "appstore-discounts"
genre: "other"
url: "https://github.com/appstore-discounts/appstore-discounts"
flags: ["unverified"]
risk_notes: "READMEは全地域の対応を「theoretically」としており、全App Storeでの動作は確認できない。投稿抜粋は無料リソース探索について述べているが、このリポジトリのREADMEが説明するのはApp Store割引追跡であり、投稿抜粋との関連は確認できない。"
repo: "appstore-discounts/appstore-discounts"
stars: 415
forks: 25
open_issues: 7
size_kb: 4801319
language: "TypeScript"
created: "2024-07-19"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 78
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137837883944034769"]
fetched_at: "2027-01-01T18:13:01.219522+00:00"
---

# appstore-discounts

## 出来ること

- 有料アプリランキングと価格変化を定期的に追跡し、アプリやアプリ内課金の値下げ情報をRSS、Telegram、DingTalkで配信する。READMEには追跡対象アプリの自動更新と、値下げ頻度に応じた通知停止の機能も記載されている。

## 目的・背景

- アプリ価格の変動を手作業で確認する負担を減らし、値下げ情報を購読者に届けることを目的とする。

## 依存関係

- READMEでは、アプリ情報と価格の取得にiTunes Search APIおよびアプリ詳細ページを使うと説明している。定期実行と更新処理にはGitHub Actionsを使用する。

## 実行条件

- README記載の運用ではGitHub Actionsのスケジュール実行を使い、180分ごとに処理する。Telegram・DingTalk通知の設定方法や必要な認証情報など、個別の導入条件は添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 購読者は対象地域のRSSを購読するか、README記載のTelegramまたはDingTalkチャンネルに参加する。運用者向けの導入手順は添付READMEに記載がない。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "PostHog"
genre: "other"
url: "https://github.com/PostHog/posthog"
repo: "PostHog/posthog"
license: "unknown"
stars: 41750
language: "Python"
created: "2020-01-23"
updated: "2026-12-22"
forks: 3867
open_issues: 2946
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7966733
archived: false
flags: ["unverified"]
risk_notes: "リポジトリAPIではライセンスを確認できず、提示されたREADMEにもライセンス条件の記載がありません。利用条件は不明です。GTA 6の金策情報やクールダウンを追跡する専用機能は確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2123117785115214268"]
fetched_at: "2026-12-24T10:13:33.003632+00:00"
---

# PostHog

## 出来ること

- READMEでは、イベントベースの製品分析、Web分析、ユーザーセッションのリプレイ、エラー追跡、ログ分析などを説明しています。イベントは自動取得または手動計測でき、可視化やSQLで分析できます。

## 目的・背景

- 製品の分析・運用データを集約し、ユーザー行動の把握や問題の診断に使う基盤として紹介されています。投稿文にあるゲーム内の金策ルート、ミッション、クールダウンを記録する専用機能についてはREADMEで確認できません。

## 依存関係

- READMEにはオープンソース版のホビー向けデプロイについて、Ubuntu上でDockerを使うとあります。その他の依存関係はここでは確認できません。

## 実行条件

- README記載のホビー向けデプロイは、Ubuntuマシン、メモリ8GB以上、マシンを指すDNS Aレコードを持つドメインが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、Ubuntu上で次のコマンドを実行してホビー向けインスタンスをデプロイする手順を掲載しています。

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/posthog/posthog/HEAD/bin/deploy-hobby)"
```

## 変更履歴

- 2026-12-24: 初回登録

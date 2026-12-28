---
name: "ga4-muse-connector"
genre: "mcp-server"
url: "https://github.com/keikyufun/ga4-muse-connector"
flags: ["unverified"]
risk_notes: "READMEの無料枠に関する説明は作者の記述であり、API利用料金や無料枠の適用条件は独立確認していない。記載された手順の実用性・再現性も未確認。"
repo: "keikyufun/ga4-muse-connector"
stars: 0
forks: 0
open_issues: 0
size_kb: 12
language: "Python"
created: "2026-12-25"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:34:46.298182+00:00"
---

# ga4-muse-connector

## 出来ること

- READMEによると、GA4プロパティから日別セッション数、ユーザー数、ページビュー数などのレポートを読み取る。`analytics.readonly` スコープのみを使い、GAの設定変更や編集は行わない。

## 目的・背景

- 作者はMuse向けに作成したが、誰でも使えるGA4読み取り用スクリプト集だと説明している。

## 依存関係

- READMEは`pip install -r requirements.txt`を案内しているが、添付された内容にはrequirements.txtの依存パッケージ一覧がない。

## 実行条件

- READMEの手順ではPython 3、Googleアカウント、Google Cloudプロジェクト、Google Analytics Data APIとGoogle Analytics Admin APIの有効化、OAuthデスクトップアプリのクライアントJSONが必要。Googleアカウントで2段階認証を有効にする手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Google Cloudでプロジェクトを作成し、課金を有効にせず2つのAnalytics APIを有効化する。OAuth同意画面をテスト中に設定して自分をテストユーザーに加え、デスクトップアプリのOAuthクライアントJSONを`client_secret.json`として保存する。続けて`pip install -r requirements.txt`、`python3 auth_url.py`を実行してブラウザで承認し、表示された`code=`を`python3 exchange_code.py`へ渡す。生成された`adc.json`と`client_secret.json`は公開・共有しない。最後に`python3 ga_report.py --property 123456789 --start 7daysAgo --end today --dimensions date --metrics sessions,totalUsers,screenPageViews`の形式でレポートを取得する。

## 変更履歴

- 2026-12-28: 初回登録

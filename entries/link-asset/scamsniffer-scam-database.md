---
name: "ScamSniffer Crypto Phishing Domain Blocklist"
genre: "link-asset"
url: "https://github.com/scamsniffer/scam-database"
repo: "scamsniffer/scam-database"
license: "GPL-3.0"
stars: 274
language: "unknown"
created: "2022-07-30"
updated: "2026-12-16"
forks: 83
open_issues: 340
commits_30d: 32
commit_cadence: "daily"
commits_90d: 100
size_kb: 763638
archived: false
flags: ["unverified"]
risk_notes: "公開リストは7日遅れで、リアルタイムデータは公開リストに含まれません。READMEによると、一覧は日次更新で、リアルタイム利用にはBlocklist APIの問い合わせが必要です。一覧の判定精度や個々のドメインの現状は独立に確認していません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/RoundtableSpace/status/2121728631752028298"]
fetched_at: "2026-12-16T15:27:43.453262+00:00"
---

# ScamSniffer Crypto Phishing Domain Blocklist

## 出来ること

- READMEでは、暗号資産関連のフィッシングドメインを集めた公開ブロックリストとして説明されています。wallet drainer、偽のエアドロップ・トークン請求ページ、既存プロジェクトを装うサイトなどを対象にしています。READMEには、ホスト名を一覧と照合するシェルおよびJavaScriptの例があります。

## 目的・背景

- 投稿はScamSnifferをAI暗号資産インテリジェンス端末の構成要素として列挙しています。公式READMEで確認できる用途はフィッシングドメインのブロックリストです。ウォレット監視やオンチェーン活動の追跡、コントラクト検査をこのリポジトリが提供するとは確認できません。

## 依存関係

- シェルの例はcurlとjqを使います。READMEのJavaScript例はfetch、Set、URLを使って一覧を取得し、ホスト名と親ドメインを照合します。

## 実行条件

- READMEはraw.githubusercontent.com上のdomains.jsonを取得する例を掲載しています。一覧は日次で更新され、ローカルにキャッシュする場合は1日1回を上限に更新するよう案内しています。公開一覧には7日の遅延があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのシェル例では、domains.jsonをcurlで取得し、jqのanyで指定したドメインとの完全一致を確認します。JavaScript例では、取得したドメインをSetに入れ、URLのホスト名を小文字にして、ホスト名と各親ドメインを一覧と照合します。README記載の手順であり、実用性や再現性は独立に検証していません。

## 変更履歴

- 2026-12-16: 初回登録

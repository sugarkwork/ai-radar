---
name: "Mautic"
genre: "link-service"
url: "https://github.com/mautic/mautic"
repo: "mautic/mautic"
license: "unknown"
stars: 11293
language: "PHP"
created: "2013-08-19"
updated: "2026-12-24"
forks: 3635
open_issues: 452
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 340805
archived: false
flags: ["unverified"]
risk_notes: "添付READMEにはライセンス名称・版の記載がなく、測定値もunknown。利用前に対象リリースのライセンスを確認してください。GitHub版は開発・テスト向けとされ、タグ付きリリース以外はalpha扱いで本番利用非推奨です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137059903277797404"]
fetched_at: "2026-12-28T00:19:51.106562+00:00"
---

# Mautic

## 出来ること

- マーケティングキャンペーンの自動化を行うソフトウェア。READMEでは、セグメンテーションや自動化、マルチチャネルマーケティングなどを機能として挙げています。これらの機能・効果はプロジェクト側の説明です。

## 目的・背景

- 組織がマーケティングオートメーションを導入しやすくし、利用者データを自ら管理できるようにすることを掲げています。READMEはプライバシー、拡張性、第三者SaaSに依存しない自前運用を理念・利点として説明しています。

## 依存関係

- GitHub版の導入手順ではComposerが必要とされています。READMEはComposerで必要なvendorパッケージを取得すると説明しています。

## 実行条件

- READMEはGitHub版を開発・テスト向けとし、コマンドライン操作が必要と説明しています。本番環境にはComposer経由または公式のパッケージ版を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のZIP導入手順は、リポジトリZIPを取得して展開し、`composer install`を実行した後、ブラウザーでWebインストーラーを完了する流れです。DDEVがある場合は`ddev config`、`ddev start`で初回セットアップを開始する方法も記載されています。

## 変更履歴

- 2026-12-28: 初回登録

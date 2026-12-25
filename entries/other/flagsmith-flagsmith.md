---
name: "Flagsmith"
genre: "other"
url: "https://github.com/Flagsmith/flagsmith"
repo: "Flagsmith/flagsmith"
stars: 10562
forks: 730
open_issues: 376
size_kb: 387887
language: "Python"
created: "2018-06-05"
updated: "2026-12-25"
archived: false
license: "BSD-3-Clause"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136144874319593900"]
fetched_at: "2026-12-25T05:35:50.813787+00:00"
---

# Flagsmith

## 出来ること

- 機能フラグを環境・ユーザー・セグメントごとに切り替えられる。コードを再デプロイせずに設定を変更でき、セグメントを使ったA/Bテストや多変量テストにも対応するとREADMEは説明する。

## 目的・背景

- 新機能を一部の利用者に公開して反応を集め、公開範囲を制御するためのプラットフォーム。セルフホスト、プライベートクラウド、クラウドの導入形態がある。Enterprise向けの管理機能には有効なライセンスが必要。

## 依存関係

- READMEのクイックスタートはDocker Composeを使用する。アプリへの組み込みには対応SDKを使用する。OpenFeature経由の連携も案内されている。

## 実行条件

- ローカル開発ツールはLinuxまたはmacOSとGNU Makeを想定し、WindowsではWSLを検討するよう案内されている。ブラウザー側ではクライアント用環境キーを使用し、サーバー用キーは公開しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、公式のdocker-compose.ymlを取得してDocker Composeで起動する。初回のダッシュボードで管理者と組織を作成し、JavaScript SDKを環境キーで初期化する。onChange内でhasFeature('show_demo_button')を確認して表示を切り替える。

## 変更履歴

- 2026-12-25: 初回登録

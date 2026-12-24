---
name: "highlight.io"
genre: "link-service"
url: "https://github.com/highlight/highlight"
repo: "highlight/highlight"
license: "unknown"
stars: 9404
language: "TypeScript"
created: "2020-08-20"
updated: "2026-12-10"
forks: 717
open_issues: 584
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 11
size_kb: 623084
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135754552800366712"]
fetched_at: "2026-12-24T05:28:48.466542+00:00"
---

# highlight.io

## 出来ること

- READMEでは、セッションリプレイ、エラー監視、ログ、トレースを主な機能として説明している。セッションリプレイではブラウザーセッション中の操作やDOM変更、ネットワークリクエスト、コンソールログを確認できるとしている。エラー監視ではエラーのグループ化やアラート設定、ログとトレースでは検索や関連するセッション・エラーの確認を説明している。これらはREADMEの機能説明であり、独立した実機検証ではない。

## 目的・背景

- READMEはHighlightをオープンソースのフルスタック監視プラットフォームと位置付け、アプリケーションの問題調査に必要な情報をまとめて扱うことを掲げている。

## 依存関係

- READMEに記載されたホビー向けセルフホスト手順はGitとDockerを使う。詳細な依存関係やバージョンはREADMEに記載されていない。

## 実行条件

- README記載のホビー向けセルフホストはLinux上で実行する。最低推奨要件はRAM 8GB、CPU 4コア、ディスク64GB。READMEは月間1万未満のセッション、5万未満のエラー取り込みに適するとしており、制限の詳細はセルフホストのドキュメントを参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone --recurse-submodules https://github.com/highlight/highlight` を実行し、`cd docker && ./run-hobby.sh` を実行する。Git 2.13未満では `git submodule update --init --recursive` を使う。フロントエンドの読み込み後、`https://localhost` にアクセスし、`docker/.env` の `ADMIN_PASSWORD` と有効なメールアドレスで利用する。

## 変更履歴

- 2026-12-24: 初回登録

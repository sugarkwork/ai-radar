---
name: "Projections"
genre: "other"
url: "https://github.com/githubnext/projections"
flags: ["unverified"]
risk_notes: "初期プロトタイプで機能は未完成。破壊的変更が見込まれ、文書の正確性も保証されていない。"
repo: "githubnext/projections"
stars: 1411
forks: 48
open_issues: 126
size_kb: 88609
language: "Rust"
created: "2026-11-14"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2133959314943746297"]
fetched_at: "2026-12-23T09:45:33.502620+00:00"
---

# Projections

## 出来ること

- コードベースの構造を JSON として抽出し、時点間の差分を比較してブラウザーで表示する。公開 API、CI の依存関係、DB スキーマ、依存性注入、セキュリティポリシーなどの表示例や組み込み機能がある。

## 目的・背景

- 大量のコードを行単位で読む際の負担を減らし、変更のレビューや既存構造の理解、変更計画、コーディングエージェントへの構造共有を支援する。既定では決定的な処理を重視する。

## 依存関係

- 抽出器は任意の言語やツールで実装可能。独自比較器には Common Expression Language を使用し、表示器は JavaScript で実装する。

## 実行条件

- 抽出器は開発端末や GitHub Actions など管理下の環境で実行できる。表示器はブラウザーで動作する。具体的な OS 要件やバージョン要件は README では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README が案内する SETUP.md をコーディングエージェントに渡し、対象コードベース向けの projection の設定・実装と viewer での表示を依頼する。手動で進める場合は docs/setup/quick-start.md と docs/setup/first-projection.md を参照する。

## 変更履歴

- 2026-12-23: 初回登録

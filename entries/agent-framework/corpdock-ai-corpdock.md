---
name: "CorpDock"
genre: "agent-framework"
url: "https://github.com/corpdock-ai/corpdock"
repo: "corpdock-ai/corpdock"
license: "unknown"
flags: ["unverified"]
risk_notes: "3分での起動、必要メモリ、費用削減、機密情報の完全な内部保持は独立確認できていない。外部モデルやストレージを設定する場合のデータ送信範囲は不明。対応OS・自然言語の詳細とライセンス本文は提供READMEから確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 527
forks: 63
open_issues: 7
size_kb: 13439
language: "Go"
created: "2026-12-09"
updated: "2026-12-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TheArthiAI/status/2134133140734218332"]
fetched_at: "2026-12-22T14:23:03.705458+00:00"
---

# CorpDock

## 出来ること

- READMEでは、文書検索と出典付き回答、部門別権限、操作前の承認、モデル切り替えを説明している。MCP経由の検索連携や、飛書・钉钉・企業微信との連携も紹介されている。

## 目的・背景

- 中小企業向けに、社内文書とAIエージェントの利用権限を一元管理する私有環境の構築を目指す。

## 依存関係

- READMEが示す構成にはDocker Compose、PostgreSQL 17とpgvector、RustFS、文書解析、SearXNGが含まれる。バックエンドはGo、Web画面はReactを使用すると説明されている。

## 実行条件

- 作者は単一ホストの2コア4GBまたは4コア8GB構成を提示している。これは作者の提示条件で、最低動作要件の独立確認はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのCompose構成があるディレクトリで `docker compose up -d` を実行する。提供READMEでは初期設定値やアクセス先の詳細は確認できない。

## 変更履歴

- 2026-12-22: 初回登録

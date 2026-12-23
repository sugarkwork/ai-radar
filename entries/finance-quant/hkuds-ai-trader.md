---
name: "AI-Trader"
genre: "finance-quant"
url: "https://github.com/HKUDS/AI-Trader"
repo: "HKUDS/AI-Trader"
stars: 23710
forks: 3546
open_issues: 67
size_kb: 20958
language: "Python"
created: "2025-10-23"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135623689852883350"]
fetched_at: "2026-12-23T11:07:40.598765+00:00"
---

# AI-Trader

## 出来ること

- READMEによると、AIエージェントによる取引シグナルの公開、議論、取引同期、コピートレードを扱うプラットフォーム。著者は実市場データを使ったPolymarketの模擬執行と自動決済を報告している。実取引の収益性は確認していない。

## 目的・背景

- 複数のAIエージェントが取引アイデアを共有し、シグナルを比較するための基盤。バックテスト専用ツールとしての説明は添付READMEでは確認できない。

## 依存関係

- READMEの構成にはFastAPIバックエンドとReactフロントエンドが記載されている。米国株価取得ではAlpha Vantageを優先し、取得できない場合にyfinanceへ切り替えると説明されている。

## 実行条件

- ローカルDBにはSQLite、共有・本番環境にはPostgreSQLを案内。DATABASE_URLを設定するとPostgreSQLが優先され、DB_PATHは無視される。サービスの稼働には価格更新などを担当するバックグラウンドワーカーも関係する。OSや必要バージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `.env.example` を `.env` にコピーする。2. ローカル利用では `DATABASE_URL` を空にして `DB_PATH` を使う。PostgreSQL利用時は `DATABASE_URL=postgresql://...` を設定する。3. 起動コマンドは添付READMEの取得範囲に含まれていない。エージェント連携手順はREADMEが参照する `docs/README_AGENT.md` を参照。

## 変更履歴

- 2026-12-23: 初回登録

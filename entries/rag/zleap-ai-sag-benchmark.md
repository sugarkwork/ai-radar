---
name: "SAG2"
genre: "rag"
url: "https://github.com/Zleap-AI/SAG-Benchmark"
repo: "Zleap-AI/SAG-Benchmark"
stars: 172
forks: 26
open_issues: 1
size_kb: 24849
language: "Python"
created: "2026-05-28"
updated: "2026-10-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ganfanren_ai/status/2120017344625832308"]
fetched_at: "2026-11-27T02:16:04.720704+00:00"
---

# SAG2

> 出典の確認日時: 2026-11-27 02:15 UTC ～ 2026-11-27 02:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- SQLite FTS5とBM25で質問に関連する文章を検索し、JEVで証拠としての有用性を評価、語句を展開して追加検索する多段検索方式です。READMEでは埋め込みやインデックス作成時のモデル呼び出しを必要としないと説明されています。

## 目的・背景

- SAG2論文のベンチマーク結果を再現するためのリポジトリです。README掲載の結果では、MuSiQue、2WikiMultiHopQA、HotpotQA各1,000問でのR@10がそれぞれ86.62%、97.43%、99.00%、EnterpriseRAG-Benchの470問での文書R@10が81.10%と報告されています。これらはリポジトリ記載の評価結果です。

## 依存関係

- READMEはSQLite FTS5、BM25、JEVを検索方式の構成要素として挙げています。具体的な導入依存関係は、確認できたREADMEの記載範囲では特定できません。

## 実行条件

- READMEの確認できた範囲には、必要な環境や実行条件の詳細がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの確認できた範囲にはQuick Startの目次がありますが、手順本文は含まれていないため、具体的な実行手順は確認できません。

## 変更履歴

- 2026-12-05: 初回登録

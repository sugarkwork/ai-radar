---
name: "sec-edgar"
genre: "finance-quant"
url: "https://github.com/sec-edgar/sec-edgar"
repo: "sec-edgar/sec-edgar"
license: "Apache-2.0"
stars: 1439
language: "Python"
created: "2013-11-27"
updated: "2025-12-09"
forks: 327
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14178
archived: false
flags: ["unverified"]
risk_notes: "投稿文はAIによる分析や10-K・8-Kの取得にも言及していますが、確認したREADMEにはAI分析の説明がなく、10-K・8-Kの具体的な対応例もありません。READMEで確認できた範囲は提出書類の取得と10-Qの例です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Jackmudr/status/2137115049101771197"]
fetched_at: "2026-12-27T10:41:28.401209+00:00"
---

# sec-edgar

## 出来ること

- SEC EDGARから企業の提出書類を取得できます。READMEには、単一または複数企業の10-Q取得例と、指定日以降の提出書類URLを得る例があります。

## 目的・背景

- 企業の提出書類をまとめて取得する手間を減らすためのツールです。

## 依存関係

- READMEではpipによるインストール方法を案内しています。Jupyter Notebookで使う場合はnest-asyncioのインストールと設定が必要と記載されています。

## 実行条件

- READMEの例ではPythonからsecedgarを利用し、user_agentを指定して提出書類を取得します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`pip install secedgar`でインストールします。Pythonで`from secedgar import filings, FilingType`を読み込み、`filings(cik_lookup="aapl", filing_type=FilingType.FILING_10Q, user_agent="Your name (your.name@example.com)")`のように取得対象とuser_agentを指定し、`save()`で保存します。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "AI News Brief"
genre: "other"
url: "https://github.com/frankzch/ai-news-brief"
repo: "frankzch/ai-news-brief"
license: "MIT"
stars: 61
language: "Python"
created: "2026-07-12"
updated: "2026-10-12"
forks: 14
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 13913
archived: false
flags: ["unverified"]
risk_notes: "READMEの添付本文はQuick startの途中で切れており、残りの設定手順や運用条件は確認できない。370以上の情報源は本番サイトの説明で、リポジトリには空のsource tableが同梱されるとREADMEに記載されている。日本語対応はREADMEの英語・中国語要約の記載からは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:35:21.448388+00:00"
---

# AI News Brief

## 出来ること

- RSS/Atom、Hacker News、Reddit、X、YouTube、GitHub TrendingなどからAI関連コンテンツを収集し、LLMで関連性を判定、英語・中国語の要約、タグ付け、重要度スコア付けを行う。SimHashとpgvectorによる二段階の重複排除を経てPostgreSQLに保存する、と公式READMEは説明している。

## 目的・背景

- AI関連の複数ソースをまとめ、重複を整理した日次ダイジェストを生成するセルフホスト可能なニュース集約基盤。READMEでは、370以上の情報源を追う本番サイトのエンジンと説明する一方、公開リポジトリのsource tableは空で、利用者が情報源を追加するとしている。

## 依存関係

- README記載の要件はPython 3.10以上、pgvector拡張を有効にしたPostgreSQL、OpenAI互換LLM APIキー。DeepSeekをデフォルトとしている。取得処理にはcurl_cffi、DrissionPage、httpxなどのフォールバック戦略を説明している。

## 実行条件

- READMEのQuick start冒頭では、requirements.txtからの依存導入、Playwright Chromiumのインストール、.envへのLLMキーとPostgres URLの設定、データベースでのvector拡張有効化を案内している。添付READMEはSQL例の後で途切れているため、以降の起動・設定手順は確認できない。

対応言語: 要約出力について英語と中国語を記載。その他の自然言語対応は提示されたREADME範囲では不明。（出典: https://github.com/frankzch/ai-news-brief）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEで確認できる範囲では、`pip install -r requirements.txt`、`playwright install chromium`を実行し、`.env.example`を`.env`へコピーしてLLMキーとPostgres URLを設定する。PostgreSQLで`CREATE EXTENSION IF NOT EXISTS vector;`を実行する。続きの手順は添付READMEに含まれていない。

## 変更履歴

- 2026-12-27: 初回登録

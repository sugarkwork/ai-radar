---
name: "DuckDB Skills"
genre: "coding-agent"
url: "https://github.com/open-source-on-ai/skill-DuckDB"
repo: "open-source-on-ai/skill-DuckDB"
license: "Apache-2.0"
stars: 2
language: "Python"
created: "2026-08-30"
updated: "2026-08-30"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 69
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2130873591017427233"]
fetched_at: "2026-12-28T08:37:19.231043+00:00"
---

# DuckDB Skills

## 出来ること

- DuckDBの分析機能をコーディングアシスタントから利用する6つのAgent Skillsを提供する。データベース接続とスキーマ確認、SQL実行・自然言語による分析・CSV/Parquet/JSONへの出力、各種データファイルの読み込みとビュー登録、DuckDB/DuckLake公式ドキュメント検索、Claude Codeの過去ログ検索、DuckDB CLIの導入・確認に対応するとREADMEに記載されている。

## 目的・背景

- READMEでは、DuckDB CLIとSQL形式のstate.sqlを使い、サーバーやサービスなしでセッション状態を復元する構成として説明されている。state.sqlはATTACH、LOAD、CREATE VIEW、SETなどを保持し、各Skillがduckdb -initで読み込む。

## 依存関係

- README記載の要件はPython 3.9以上（標準ライブラリのみ）とDuckDB CLI 0.9以上（1.0以上を推奨）。CLIがPATHにない場合はDUCKDB_SKILLS_CLIで場所を指定するか、install-duckdb Skillを使う。

## 実行条件

- READMEにはZCode/Codex向けに.agents/skills/、Claude Code向けに~/.claude/skills/へSkillをコピーする方法がある。CLIコマンドを実行できる環境が必要。READMEのテスト欄は、作者がWindows 10、Python 3.12、DuckDB 1.5.5で40/40通過と報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まずinstall-duckdbのduckdb_setup.py checkでCLIを確認し、read-fileのread_file.pyでデータファイルを登録、attach-dbのattach_db.pyでDBを接続する。その後query.py execでSQLを実行し、exportで出力する。書き込み例は--dry-runとプレビューSQLで確認した後、--write-modeを指定する。

## 変更履歴

- 2026-12-28: 初回登録

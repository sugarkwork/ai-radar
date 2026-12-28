---
name: "Octop"
genre: "agent-framework"
url: "https://github.com/TencentCloud/Octop"
repo: "TencentCloud/Octop"
license: "MIT"
stars: 14082
language: "Python"
created: "2026-07-08"
updated: "2026-12-28"
forks: 1975
open_issues: 788
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 80138
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Chenfacai0/status/2137296965360599383"]
fetched_at: "2026-12-28T09:23:38.379163+00:00"
---

# Octop

## 出来ること

- 公式READMEでは、Octopをセルフホスト型のAIアシスタントとして紹介しています。Web Dashboard、CLI、複数のIMチャネル、HTTP/SSE/WebSocketから利用でき、複数ユーザー・複数エージェント、文書RAG、ワークスペースに紐づくメモリ、ブラウザー自動化、リモートデスクトップ、自然言語で設定するcronタスク、MCP連携、ACP経由のOpenCode／Claude Codeへの委任などを説明しています。これらはREADME上の機能説明で、個別環境での動作を独立確認したものではありません。

## 目的・背景

- READMEは、家庭や小規模チーム向けに、会話・ワークスペース・認証情報を利用者側の環境で管理しながら、複数の専門エージェントを使える基盤として説明しています。

## 依存関係

- README記載の主な構成はPython 3.12以上、FastAPI、uvicorn、Octop Harness、Octop Gateway、SQLite（既定）またはPostgreSQL（任意）、React 18、TypeScript、Vite、Ant Design、APScheduler、agent-client-protocolです。

## 実行条件

- READMEのバッジにはPython 3.12以上とあります。単一プロセスでWebダッシュボード、CLI、IM連携、cronを提供し、制御用DBはSQLiteが既定でPostgreSQLも選択可能と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文にはQuick Startへの目次リンクはありますが、導入コマンドを含む手順本文は含まれていません。このため、具体的なセットアップ手順は確認できません。

## 変更履歴

- 2026-12-28: 初回登録

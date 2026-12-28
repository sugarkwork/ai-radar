---
name: "AgentSkillsHub"
genre: "other"
url: "https://github.com/zhuyansen/agent-skills-hub"
repo: "zhuyansen/agent-skills-hub"
license: "MIT"
stars: 539
language: "HTML"
created: "2026-03-06"
updated: "2026-12-28"
forks: 58
open_issues: 78
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 165627
archived: false
flags: ["unverified"]
risk_notes: "267,000+件の掲載、8時間ごとの更新、評価・セキュリティ判定の品質はREADME上の説明であり、この確認では独立検証していない。投稿にある文章作成スキルの比較結果も未検証。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GoSailGlobal/status/2125489775650246691"]
fetched_at: "2026-12-28T16:38:12.253815+00:00"
---

# AgentSkillsHub

## 出来ること

- READMEによると、GitHub上のClaude Skills、MCPサーバー、Codex Skills、AIエージェントツール等を収集・分類し、品質スコア、比較機能、用途別ページ、検索、APIで探せるディレクトリを提供する。READMEは8時間ごとの自動更新も説明している。これらの掲載規模や評価品質は独立確認していない。

## 目的・背景

- Claude Code、Cursor、Windsurf、Cline、OpenAI Codexなどを使う利用者が、GitHub上のエージェント関連ツールやスキルを探しやすくすることを目的としている。

## 依存関係

- README記載の構成は、バックエンドがPython 3.12、FastAPI、SQLAlchemy、httpx、フロントエンドがReact 18、TypeScript、Vite、TailwindCSS v4。データベースはSupabase (PostgreSQL) またはローカルSQLite。

## 実行条件

- READMEのQuick Startでは、バックエンドはPython 3.12の仮想環境、requirements.txtの依存関係、.envへのGITHUB_TOKEN設定、uvicornでの起動を記載。フロントエンドはnpm install後にnpm run devで起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、バックエンドはbackendでPython 3.12の仮想環境を作成してrequirements.txtをインストールし、.env.exampleを.envへコピーしてGITHUB_TOKENを設定、uvicorn app.main:app --reloadで起動する。フロントエンドはfrontendでnpm install、npm run devを実行する。

## 変更履歴

- 2026-12-28: 初回登録

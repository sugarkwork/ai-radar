---
name: "ApeAdmin"
genre: "other"
url: "https://github.com/KevinLiss/ApeAdmin"
flags: ["unverified"]
risk_notes: "機能の説明はREADMEに基づく。実用性・再現性は未確認。データ範囲による絞り込みはユーザー一覧に実装済みで、他のリソースは順次対応と記載されている。 GitHub APIでライセンスを確認できていません。"
repo: "KevinLiss/ApeAdmin"
stars: 136
forks: 21
open_issues: 11
size_kb: 45730
language: "Python"
created: "2026-08-25"
updated: "2026-11-26"
archived: false
license: "unknown"
commits_30d: 16
commits_90d: 35
commit_cadence: "weekly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/bkdgiffug/status/2134607242401927286"]
fetched_at: "2026-12-21T00:28:04.373263+00:00"
---

# ApeAdmin

## 出来ること

- FastAPI＋Vue 3の管理基盤。READMEによると、ユーザー・役割・メニュー・部門の管理、RBAC、操作ログを提供する。MCPのStreamable HTTPと旧SSEをサポートし、権限に応じたツール表示と呼び出し監査を行う。業務機能はプラグインとして追加できる。

## 目的・背景

- 管理基盤と業務プラグインを分離し、管理機能をAIエージェントから利用できるようにする構成。READMEではMCPとFunction CallingにRBACを適用すると説明している。

## 依存関係

- バックエンドはFastAPI、SQLAlchemy 2.0、Alembic。フロントエンドはVue 3.5、Vite 6、TypeScript 5.7、Element Plus 2.14、Pinia。DBはSQLiteまたはMySQL。Redisは任意で、多重worker構成では必要と記載されている。

## 実行条件

- README記載の対象版は2.8.2、Python 3.11以上。Windows、Linux、macOSを対象としている。AI助手の利用には対応モデルのAPIキー設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、backendで仮想環境を作成・有効化し、`pip install -e .`、`uvicorn src.main:app --reload --host 0.0.0.0 --port 8000` を実行する。frontendで `npm install`、`npm run dev` を実行。`/setup` でDBと管理者情報を設定し、案内に従ってバックエンドを再起動する。SQLiteは初期設定不要とされる。

## 変更履歴

- 2026-12-21: 初回登録

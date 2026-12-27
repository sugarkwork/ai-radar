---
name: "WareTwin"
genre: "other"
url: "https://github.com/WayneChou-bot/WareTwin"
repo: "WayneChou-bot/WareTwin"
license: "MIT"
stars: 177
language: "TypeScript"
created: "2026-08-22"
updated: "2026-09-11"
forks: 73
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 11523
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131365884887261688"]
fetched_at: "2026-12-27T17:30:52.117949+00:00"
---

# WareTwin

## 出来ること

- 倉庫の3Dデジタルツインで、20台の自律搬送ロボット、コンベヤー、梱包ステーション、充電器を含むシミュレーションを実行する。ロボットの搬送、低バッテリー時の引き継ぎ、障害物回避、タスク割り当てを扱う。ロボット故障やコンベヤー停止などのシナリオ注入、基準状態と比較するwhat-ifシミュレーション、AI Operations Copilotも掲載されている。READMEでは、AI機能はAPIキーなしのデモモードでも実行でき、デモモードではAPI料金が発生しないとしている。

## 目的・背景

- 実環境への配備前に、倉庫運用やロボット群のシナリオをシミュレーションするためのブラウザー型デジタルツイン。READMEは、統合GPU搭載ノートPCで動作し、RTX、ROS、クラウドを必須としないと説明している。

## 依存関係

- フロントエンドはReact 18、TypeScript、Vite、React Three Fiber、zustand。バックエンドはFastAPI、Pydantic v2、asyncio、SQLite。フロントエンド単独のTypeScriptフォールバックエンジンもREADMEに記載されている。

## 実行条件

- README記載の前提条件はNode 18以上、Python 3.11。バックエンドは依存パッケージをインストールしてuvicornで起動し、フロントエンドはnpm install後にnpm run devで起動する。AIのライブモデル利用にはbackend/.envへのOPENAI_API_KEY設定が必要。デモモードはキーなしで利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startに従い、リポジトリをcloneする。backendでPython 3.11環境を用意し、`pip install -r requirements-dev.txt`の後、`uvicorn app.main:app --reload --port 8000`を実行する。別のターミナルでfrontendに移動し、`npm install`、`npm run dev`を実行する。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "LLM Council"
genre: "agent-framework"
url: "https://github.com/karpathy/llm-council"
repo: "karpathy/llm-council"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEで作者はサポートを行わず、現状のまま提供すると述べている。ライセンスは確認できていない。 GitHub APIでライセンスを確認できていません。"
stars: 28045
forks: 4659
open_issues: 150
size_kb: 262
language: "Python"
created: "2025-11-22"
updated: "2025-11-22"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RealMarvelX/status/2138123665031971287"]
fetched_at: "2026-12-30T06:07:43.114775+00:00"
---

# LLM Council

## 出来ること

- 複数のLLMに同じ質問を送り、各回答を表示する。続いて各LLMが他の回答を匿名で評価・順位付けし、指定したChairmanモデルが最終回答をまとめる。

## 目的・背景

- 作者は、複数のLLMの回答と相互評価を並べて確認するために作ったと説明している。READMEでは、土曜日に作った実験的なプロジェクトで、サポートや継続的な改善を予定していないとしている。

## 依存関係

- README記載の構成は、Python 3.10以降、FastAPI、async httpx、OpenRouter API、React、Vite、react-markdown。Python依存関係はuv、フロントエンド依存関係はnpmで管理する。

## 実行条件

- OpenRouter APIキーをプロジェクトルートの.envに設定する。READMEは必要なクレジットの購入または自動チャージの登録を案内している。APIキーや利用料金の詳細条件はこのREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、ルートで`uv sync`を実行し、`frontend`で`npm install`を実行する。ルートに`.env`を作成して`OPENROUTER_API_KEY`を設定し、`./start.sh`で起動する。手動起動の場合は、別々のターミナルで`uv run python -m backend.main`と`cd frontend && npm run dev`を実行する。

## 変更履歴

- 2026-12-30: 初回登録

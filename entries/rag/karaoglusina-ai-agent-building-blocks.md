---
name: "AI Agent Building Blocks"
genre: "rag"
url: "https://github.com/karaoglusina/AI-agent-building-blocks"
repo: "karaoglusina/AI-agent-building-blocks"
license: "MIT"
stars: 35
language: "Python"
created: "2026-01-26"
updated: "2026-07-17"
forks: 8
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4674
archived: false
flags: ["unverified"]
risk_notes: "作者は学習ノートとして公開し、best-effortで保守すると説明。全スクリプトのテストはTEST_MODEでの実行確認であり、出力の正しさを検証しない。全依存関係の導入には複数GBを要するとREADMEに記載。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2126654635301630262"]
fetched_at: "2027-01-02T16:03:56.517900+00:00"
---

# AI Agent Building Blocks

## 出来ること

- AIエージェント開発の構成要素を学ぶためのPythonリファレンス。READMEでは208本の短いスクリプトを掲げ、OpenAI API、構造化出力、Embedding、ベクトル検索、RAG、エージェントのオーケストレーションやメモリ、評価、マルチエージェント、FastAPI、Docker、PostgreSQL・pgvector、可観測性、ガードレール、ファインチューニング、マルチモーダル処理などを5段階で案内している。例題には求人市場分析エージェントを使う。

## 目的・背景

- 作者は、AIエージェントに関わる要素の全体像と各パターンの例を先に把握し、設計時の判断や参照に役立てる目的で公開した学習ノートと説明している。広く概観する構成で、深い解説を目的とはしていない。

## 依存関係

- READMEのQuick Startではuvを使い、Phase 1は`uv sync --group phase-1`で導入する。Phase 2以降では各フェーズの依存関係に加えてspaCy・NLTKのデータを`python utils/setup_models.py`で取得する手順を記載。全グループ導入はtorch、transformers、faiss、bertopicなどを含み数GBとされる。

## 実行条件

- READMEはPythonスクリプトを実行する手順を示す。Phase 1の例は`TEST_MODE=1`でAPI呼び出しを省いて実行できるが、該当フェーズの依存パッケージは必要。実際にAPIを呼ぶ例ではOpenAI APIキーを`.env`に設定する。README記載の全スクリプト確認はTEST_MODEでのスモークテストで、出力の正しさを検証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてディレクトリへ移動し、`uv sync --group phase-1`を実行。APIキーなしで例を試す場合は、README記載の`TEST_MODE=1 python "scripts/phase-1-foundations/1.1-openai-basics/01_basic_call.py"`を実行する。概念説明は`modules/`から参照できる。

## 変更履歴

- 2027-01-02: 初回登録

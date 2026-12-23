---
name: "AI Engineering Fundamentals"
genre: "other"
url: "https://github.com/elrincondeldev/AI-Engineering-Fundamentals"
repo: "elrincondeldev/AI-Engineering-Fundamentals"
stars: 156
forks: 16
open_issues: 0
size_kb: 2015
language: "Python"
created: "2026-11-11"
updated: "2026-11-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2133927523784237138"]
fetched_at: "2026-12-23T10:40:38.848802+00:00"
---

# AI Engineering Fundamentals

## 出来ること

- LLMプレイグラウンド、RAGによるサポートチャットボット、検索エージェント、深層調査エージェントの構築を演習できる。READMEでは引用付き回答、評価、個人情報のマスキングなどを扱うと説明している。

## 目的・背景

- LLMアプリの仕組みを実装を通じて学ぶ無料コース。トークン化、評価、プロンプト、検索、エージェント、推論を段階的に扱う。著者の説明では全10モジュールと総合演習で約85時間。

## 依存関係

- README指定の基本ツールはGitとuv。既定の演習は決定論的な模擬モデルを使用する。任意でOllamaまたはOpenAI互換エンドポイントを利用できる。

## 実行条件

- 基本的なPython、Git、コマンドラインの知識を前提とする。uvでPython 3.12を準備する構成。著者によれば既定の演習はCPU上でオフライン実行でき、APIキーやGPUは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/elrincondeldev/AI-Engineering-Fundamentals.git`
2. `cd AI-Engineering-Fundamentals`
3. `python3 tools/check_setup.py`
4. `cd modules/01-how-llms-are-built/lab`
5. `uv sync`
6. `uv run pytest`
7. `uv run lab --help`

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Scope Recall"
genre: "rag"
url: "https://github.com/c410979729-bit/scope-recall-hermes"
repo: "c410979729-bit/scope-recall-hermes"
license: "MIT"
stars: 42
language: "Python"
created: "2026-11-13"
updated: "2026-12-24"
forks: 6
open_issues: 0
commits_30d: 29
commit_cadence: "daily"
commits_90d: 100
size_kb: 16695
archived: true
flags: ["unverified"]
risk_notes: "READMEはこのリポジトリをアーカイブ済みの一時的な開発スナップショット（4.2.2〜4.2.3.dev1）とし、現在の開発先を別の公式リポジトリとして案内しています。ベンチマーク値や性能はREADMEの作者側記載であり、独立実測として確認していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124352205700346355"]
fetched_at: "2026-12-26T20:27:15.772569+00:00"
---

# Scope Recall

## 出来ること

- READMEによると、会話ターンをローカルSQLiteに保存し、語彙・構造化claim・日付・ベクトルの各検索経路を組み合わせて記憶を検索します。ベクトル検索とローカルONNX rerankerは任意。Hermes、Codex、Claude Code、MiniMax Code、Antigravity、WorkBuddy、DeepSeek Harness、Cherry Studioへの接続を記載しています。

## 目的・背景

- 複数のAIコーディング・デスクトップアシスタントで共有できる、出典参照付きの長期記憶を提供するプロジェクトです。READMEはローカルファースト、明示的なスコープ境界、SQLiteを真実の保存先とする設計を説明しています。

## 依存関係

- READMEのQuick startではPython 3.11〜3.14を要求し、`python -m pip install -U "hermes-scope-recall[codex]"`でインストールする手順を掲載しています。[codex] extraは、デスクトップおよびCLIホストで使う共有MCPサーバー依存関係を導入すると説明されています。

## 実行条件

- Python 3.11〜3.14。READMEでは、モデルキーやトークン予算なしで会話保存と語彙検索を開始でき、ベクトル経路やローカルONNX rerankingは任意としています。対象リポジトリはREADME上でアーカイブ済みの開発スナップショットと明記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`python -m pip install -U "hermes-scope-recall[codex]"`。その後の設定・起動手順は、ここに提供されたREADME本文の範囲では確認できません。

## 変更履歴

- 2026-12-26: 初回登録

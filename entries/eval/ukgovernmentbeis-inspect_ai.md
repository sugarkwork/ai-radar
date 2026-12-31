---
name: "Inspect AI"
genre: "eval"
url: "https://github.com/UKGovernmentBEIS/inspect_ai"
repo: "UKGovernmentBEIS/inspect_ai"
license: "MIT"
stars: 3731
language: "Python"
created: "2023-11-14"
updated: "2026-12-31"
forks: 1233
open_issues: 608
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 525101
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138301137576939903"]
fetched_at: "2026-12-31T18:58:53.573070+00:00"
---

# Inspect AI

## 出来ること

- LLM評価用のフレームワーク。READMEによると、プロンプト設計、ツール利用、複数ターンの対話、モデル採点評価の機能を備え、200件超の既成評価を任意のモデルで実行できる。

## 目的・背景

- UK AI Security Instituteが作成したLLM評価フレームワーク。新しい引き出し方や採点手法などの拡張は、他のPythonパッケージで提供できるとREADMEに記載されている。

## 依存関係

- 開発環境の依存関係はpyproject.tomlに定義され、uv.lockで固定される。開発用セットアップではuv 0.13.4以降とPython 3.11.5以降が必要。

## 実行条件

- 開発環境の手順は、リポジトリをcloneし、uv sync --lockedを実行する。これは開発環境の手順としてREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発用: `git clone https://github.com/UKGovernmentBEIS/inspect_ai.git`、`cd inspect_ai`、`uv sync --locked`。利用開始の案内先としてREADMEは https://inspect.aisi.org.uk/ を挙げている。

## 変更履歴

- 2026-12-31: 初回登録

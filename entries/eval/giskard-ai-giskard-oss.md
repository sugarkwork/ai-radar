---
name: "Giskard OSS"
genre: "eval"
url: "https://github.com/Giskard-AI/giskard-oss"
repo: "Giskard-AI/giskard-oss"
license: "Apache-2.0"
stars: 6033
language: "Python"
created: "2022-03-06"
updated: "2026-12-26"
forks: 607
open_issues: 114
commits_30d: 55
commit_cadence: "daily"
commits_90d: 100
size_kb: 183386
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137253680118452508"]
fetched_at: "2026-12-27T23:55:12.526497+00:00"
---

# Giskard OSS

## 出来ること

- Giskard v3 はエージェントやLLMベースのシステムの評価・テストを行う。`giskard-checks` はシナリオ、組み込みチェック、LLM-as-judgeによる評価を提供し、回帰、RAG回答の根拠性、安全ルール、複数ターンの会話を検査できる。`giskard-scan` はプロンプトインジェクション、ジェイルブレイク、有害コンテンツ等を対象に脆弱性スキャンを行う。これらはREADMEに記載された機能説明であり、個別環境での有効性を示す実測ではない。

## 目的・背景

- READMEによると、v3は動的な複数ターンのエージェントテスト向けに作り直されたモジュール構成。v2は引き続き利用できるが、積極的な保守は終了している。v2の表形式MLモデル向けレガシースキャンのみv2専用と説明されている。

## 依存関係

- 基本の `giskard` インストールは Checks とその依存関係を含む。`scan` extra は `giskard-scan` を追加し、LLM judgeやgeneratorには `openai`、`anthropic` 等のプロバイダーextraと対応するAPIキーが必要。

## 実行条件

- Python 3.12以上。READMEの脆弱性スキャン例は非同期関数と `asyncio.run` を使用し、`vulnerability_scan` に対象エージェント、説明、言語リストを渡す。例では `languages=["en"]`。

対応言語: READMEの `vulnerability_scan` 実行例では `languages=["en"]` を指定している。対応言語全体はこの例だけでは確認できない。（出典: https://github.com/Giskard-AI/giskard-oss）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install "giskard[scan]"` でスキャン機能を導入する。LLMプロバイダーextraを追加して対応するAPIキーを設定し、`giskard.scan` から `vulnerability_scan` をインポートする。READMEの例では非同期エージェントを `target`、対象の説明を `description`、`["en"]` を `languages` に指定して実行する。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Data Formulator"
genre: "agent-framework"
url: "https://github.com/microsoft/data-formulator"
repo: "microsoft/data-formulator"
license: "MIT"
stars: 17693
language: "Python"
created: "2024-06-07"
updated: "2026-11-22"
forks: 1745
open_issues: 125
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 59575
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119629298684576041"]
fetched_at: "2026-11-23T01:20:30.245718+00:00"
---

# Data Formulator

> 出典の確認日時: 2026-11-23 01:19 UTC ～ 2026-11-23 01:20 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ファイル、データベース、データウェアハウス、BIツールなどのデータソースを接続し、AIエージェントを使ってデータを探索・分析し、可視化できます。Data Threadsで分析の問いを分岐し、異なる分析経路を比較できます。READMEではCSV、TSV、Excel、JSON、スクリーンショット、テキスト、データベースなどから始められると説明されています。

## 目的・背景

- データソース間の関係を把握してから分析を始めることや、探索中に変化する問いと分析経路を管理することを支援するため、接続情報を扱うデータメモリと、問いを分岐・比較できる視覚的な作業空間を提供します。

## 依存関係

- READMEには、uvまたはpipでのパッケージ導入と、Docker Composeでの起動方法が記載されています。モデルサポートとしてOpenAI、Azure、Ollama、AnthropicをLiteLLM経由で挙げています。

## 実行条件

- uv、pip、Docker Compose、または開発者向けのローカルビルドで利用できます。uvまたはpipで起動するとブラウザーで開くと説明されています。デスクトップ版はWindowsとmacOS向けの自動プレビュー配布物で、READMEは未署名・未公証であると注意しています。

対応言語: UIの対応言語として英語・中国語が記載されています。自然言語による分析入力や生成についての対応言語は、提示されたREADME抜粋から確認できません。（出典: https://github.com/microsoft/data-formulator）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを利用する場合は `uvx data_formulator` を実行します。pipの場合は `pip install data_formulator` の後に `python -m data_formulator` を実行します。READMEにはDockerの場合 `docker compose up --build` と記載されています。

## 変更履歴

- 2026-12-05: 初回登録

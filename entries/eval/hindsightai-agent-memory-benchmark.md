---
name: "AMB — Agent Memory Benchmark"
genre: "eval"
url: "https://github.com/hindsightai/agent-memory-benchmark"
repo: "hindsightai/agent-memory-benchmark"
license: "unknown"
stars: 185
language: "Python"
created: "2026-03-11"
updated: "2026-12-22"
forks: 66
open_issues: 46
commits_30d: 22
commit_cadence: "daily"
commits_90d: 62
size_kb: 1004918
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは取得済み情報で確認できず、unknown。READMEに記載された評価設計や結果の独立再現性は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ruyi3699/status/2124424646389018730"]
fetched_at: "2026-12-26T23:18:03.497244+00:00"
---

# AMB — Agent Memory Benchmark

## 出来ること

- エージェント向けメモリシステムを、精度・速度・トークンコストなどで評価するベンチマーク。READMEでは、データセットの取り込み、関連コンテキストの検索、Geminiによる回答生成、別のGemini呼び出しによる採点を説明している。検索のみで評価するデータセットもあり、PrecisionMemBenchでは回答生成やLLM採点を行わず、指定されたbelief-ID集合の条件を満たす割合をスコアにする。

## 目的・背景

- 作者は、既存ベンチマークが長いコンテキスト窓を持つモデルや、会話履歴を扱うチャットボット中心の評価ではエージェント向けメモリを十分に区別できないとして、ツール呼び出しをまたぐ記憶、文書調査で得た知識、複数段階の意思決定に使う選好などを評価する目的でAMBを作ったと説明している。データセット、プロンプト、採点ロジック、結果を公開するとREADMEに記載されている。これらは作者の説明であり、独立した比較評価の確認ではない。

## 依存関係

- README記載の実行要件はPython 3.11以上とGemini APIキー。`.env`または環境変数に`GEMINI_API_KEY`を設定する。MemBenchを使う場合は`MEMBENCH_DATA_PATH`も必要。

## 実行条件

- READMEには`uv run amb providers`で利用可能なデータセットとメモリプロバイダーを確認し、`uv run amb run --dataset personamem --domain 32k --memory bm25`で実行する例がある。`--query-limit`でクエリ数を制限でき、結果は`outputs/{dataset}/{memory}/{mode}/{domain}.json`に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのSetupに従い`.env`を作成して`GEMINI_API_KEY`を設定する。2. `uv run amb providers`でデータセットとプロバイダーを確認する。3. `uv run amb run --dataset personamem --domain 32k --memory bm25 --query-limit 20`のようにベンチマークを実行する。4. `uv run amb view`で結果を閲覧する。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "τ²-bench"
genre: "eval"
url: "https://github.com/sierra-research/tau2-bench"
repo: "sierra-research/tau2-bench"
license: "MIT"
stars: 2665
language: "Python"
created: "2025-06-09"
updated: "2026-12-20"
forks: 735
open_issues: 480
commits_30d: 29
commit_cadence: "daily"
commits_90d: 100
size_kb: 456961
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134989027245707756"]
fetched_at: "2026-12-21T23:06:39.865853+00:00"
---

# τ²-bench

## 出来ること

- READMEによると、顧客サービスエージェントを複数の領域で評価するシミュレーション枠組みです。テキストのターン制評価と、リアルタイム音声APIを使った全二重音声評価に対応し、ポリシー、エージェント用ツール、タスクを領域ごとに定義できます。READMEには airline、retail、telecom、banking_knowledge、intake などの領域が記載されています。

## 目的・背景

- ツール・エージェント・ユーザーの対話を実世界の領域における顧客サービスシナリオで評価することを目的とするベンチマークです。READMEでは、τ-bench 2.0のテキスト・音声評価、6言語のタスクセット、評価後の音声・言語関連ジャッジを説明しています。

## 依存関係

- READMEには、コア機能に加えて音声、banking_knowledge、Gymnasium RLインターフェース、開発用の各オプション依存を uv の extras で導入する手順があります。音声機能ではmacOS上のPortAudioとFFmpegも必要とされています。

## 実行条件

- READMEのバッジと注記ではPython 3.12以上、かつ3.14未満が必要とされています。実行には uv と利用するLLM/APIプロバイダーのキーを設定する手順が示されています。音声実行では音声用の追加キーと自身で作成した caller voice ID が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/sierra-research/tau2-bench`、`cd tau2-bench`、`uv sync`。次に `.env.example` を `.env` にコピーしてAPIキーを設定し、例として `tau2 run --domain airline --agent-llm gpt-4.1 --user-llm gpt-4.1 --num-trials 1 --num-tasks 5` を実行します。結果は `data/simulations/` に保存され、`tau2 view` で閲覧できます。

## 変更履歴

- 2026-12-22: 初回登録

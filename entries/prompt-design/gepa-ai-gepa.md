---
name: "GEPA"
genre: "prompt-design"
url: "https://github.com/gepa-ai/gepa"
repo: "gepa-ai/gepa"
license: "MIT"
stars: 7994
language: "Jupyter Notebook"
created: "2025-08-05"
updated: "2026-12-14"
forks: 683
open_issues: 219
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 80
size_kb: 133939
archived: false
flags: ["unverified"]
risk_notes: "READMEにはPython 3.15対応がmainブランチ上のコアとgepa[dspy]に限られ、PyPIリリースへの反映待ちと記載。gepa[full]とgepa[confidence]は依存関係が対応するまでPython 3.10–3.14を使うよう案内されている。README記載の性能・利用実績は独立検証されていない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136568163445952867"]
fetched_at: "2026-12-25T22:37:16.895952+00:00"
---

# GEPA

## 出来ること

- プロンプト、コード、エージェント構成、設定などのテキストパラメータを、評価指標に基づいて最適化するPythonフレームワーク。評価器が返すスコアと、ログ等の診断情報を使い、候補の反省・変異・選択を反復する。DSPy連携や独自アダプターも用意されている。

## 目的・背景

- 単一の報酬値だけでなく、エラーやプロファイリング情報などの実行トレースをLLMに読ませ、候補が失敗した理由を診断して改善案に反映する設計。

## 依存関係

- コアの callable model と evaluator は追加依存なしで利用可能とREADMEに記載。DSPy、confidence等の任意連携には追加依存がある。

## 実行条件

- Pythonパッケージとしてpipで導入する。READMEではPython 3.15はmainブランチのコアとgepa[dspy]で対応し、PyPIリリースへの反映前と説明。gepa[full]とgepa[confidence]は依存関係が対応するまでPython 3.10–3.14を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install gepa` の後、`gepa.optimize()` にseed_candidate、trainset、valset、task_lm、reflection_lm、max_metric_callsを渡す。READMEの例では `gepa.examples.aime.init_dataset()` でデータを取得し、最適化後に `result.best_candidate` から改善されたプロンプトを参照する。

## 変更履歴

- 2026-12-25: 初回登録

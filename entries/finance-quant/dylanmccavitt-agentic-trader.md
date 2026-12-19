---
name: "agentic-trader"
genre: "finance-quant"
url: "https://github.com/dylanmccavitt/agentic-trader"
repo: "dylanmccavitt/agentic-trader"
license: "MIT"
language: "Python"
created: "2026-06-13"
updated: "2026-06-13"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 124
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された取引制御の実効性、注文ゲートを迂回できないという保証、バックテスト値は独立に検証していない。実際の運用成果・再現性は未確認。手順はmacOS、Claude Code、Robinhood公式Agentic Trading connector等を前提とする。"
stars: 2
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/RoundtableSpace/status/2122045721193124019"]
fetched_at: "2026-12-19T18:14:13.117265+00:00"
---

# agentic-trader

## 出来ること

- READMEによると、ヘッドレスのClaude CodeセッションからRobinhood MCPを使って注文を確認・発注し、注文前に決定論的なPreToolUseフックで制御する構成。株式とオプションに別々のゲートがあり、ドライラン設定、銘柄・口座の許可リスト、注文上限、日次注文数制限、市場時間、ドローダウン停止などを実装していると説明されている。戦略は差し替え可能な例として提供され、ペーパー取引の戦略群も記載されている。これらはREADMEでの機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、モデルの指示遵守に安全性を依存させず、注文前の決定論的ゲート、設定、ファイル権限などで制御するハーネスを主眼としていると説明する。記載されたバックテストについては、SPYの1993–2026年で戦略CAGR 4.9%、買い持ち10.8%、Sharpe 0.79、最大ドローダウン−14.8%、勝率77%、年約8回取引、マーケットエクスポージャー14%とREADMEにある。値の算出条件や再現性は独立確認していない。

## 依存関係

- READMEでは依存関係をルートのpyproject.tomlとコミット済みuv.lockで管理し、pandas、yfinance、開発用pytestを挙げている。また、Claude Code、Robinhood公式Agentic Trading connector、macOSのlaunchdを使う構成と説明している。

## 実行条件

- README記載の環境・前提はmacOS、Claude Code、Robinhood公式Agentic Trading connector、uv管理のPython環境。`uv sync`で環境を構築し、`uv run scripts/<x>.py`でスクリプトを実行する。launchdスケジューラは`bash scripts/install-launchd.sh`で導入する。初回設定は`cp state/state.example.json state/state.json`と、実口座番号を含む`config.local.json`の作成。READMEによると両ファイルが揃うまでは注文ゲートが注文をブロックする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、まずリポジトリのルートで`uv sync`を実行する。`state/state.example.json`を`state/state.json`へコピーし、実口座番号を設定した`config.local.json`を作成する。設定を確認したうえで、必要なら`bash scripts/install-launchd.sh`によりlaunchdスケジューラを導入する。バックテストは`uv run scripts/backtest.py`で再現する手順が示されている。実口座での利用前にはREADME記載の設定・注文制御を利用者自身が確認する必要がある。

## 変更履歴

- 2026-12-19: 初回登録

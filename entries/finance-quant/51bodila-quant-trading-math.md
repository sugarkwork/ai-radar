---
name: "Quant Trading Math"
genre: "finance-quant"
url: "https://github.com/51bodila/quant-trading-math"
repo: "51bodila/quant-trading-math"
license: "MIT"
stars: 4183
language: "Python"
created: "2026-12-09"
updated: "2026-12-10"
forks: 906
open_issues: 9
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 1239
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はTradingView向けPine Script v6のセッション別VWAP指標を説明している。一方、対象リポジトリのREADMEは定量取引の数理を扱うPython関数とMCPサーバーを説明しており、投稿の指標が含まれるとは確認できない。 投稿のセッション別VWAP指標がこのリポジトリに含まれることは確認できません。README記載の機能・テスト数・利用例は作者側の説明です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2133078256136200437"]
fetched_at: "2026-12-26T04:40:57.162336+00:00"
---

# Quant Trading Math

## 出来ること

- READMEは、確率、統計、線形代数、最適化、時系列、確率過程、デリバティブ、ポートフォリオ・リスク、マーケットマイクロストラクチャ、リサーチ・機械学習の10分野について、50の公式とPython関数を掲げています。戦略リターンCSVを使う`qtmath-check`の例と、Claude、Cursor、Codex向けMCPサーバーの接続手順も掲載されています。

## 目的・背景

- READMEは、定量取引ボットの数理とPython実装を一つのリポジトリにまとめるものと説明しています。投稿が紹介するTradingView向けPine Script v6のセッション別VWAP指標との同一性は確認できません。

## 依存関係

- READMEは依存関係をnumpyとscipyと記載しています。

## 実行条件

- README記載のインストール例は`pip install git+https://github.com/51bodila/quant-trading-math`です。Pythonから`qtmath`を利用し、MCPサーバーは`qtmath-mcp`で起動する手順が示されています。コマンドが見つからない場合は`python -m qtmath.mcp_server`を使う案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall例でpipからインストールし、Pythonで`import qtmath as qm`を実行します。例として`qm.kelly_fraction(...)`や`qm.black_scholes_call(...)`が掲載されています。

## 変更履歴

- 2026-12-26: 初回登録

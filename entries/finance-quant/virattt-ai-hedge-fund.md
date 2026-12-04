---
name: "AI Hedge Fund"
genre: "finance-quant"
url: "https://github.com/virattt/ai-hedge-fund"
repo: "virattt/ai-hedge-fund"
stars: 64894
forks: 11397
open_issues: 197
size_kb: 4552
language: "Python"
created: "2024-11-29"
updated: "2026-11-09"
archived: false
license: "MIT"
commits_30d: 16
commits_90d: 60
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/51bodila/status/2126442784148337083"]
fetched_at: "2026-11-29T01:32:06.059310+00:00"
---

# AI Hedge Fund

## 出来ること

- READMEによると、対話型ターミナルアプリにPaper tradingとBacktestingのモードがあります。Paper tradingでは仮想資金で市場日のセッションを記録し、実行前に判断内容を確認する承認手順があります。Backtestingでは過去データでファンドを再生し、ベンチマークと比較する株式曲線を表示します。READMEは、このシステムは実際の取引を行わないと明記しています。

## 目的・背景

- READMEでは、AIによる取引判断を探るための概念実証であり、教育・研究目的に限ると説明されています。実際の取引や投資を目的としたものではありません。

## 依存関係

- README記載の利用には、価格・ファンダメンタルズ・決算データ用のFinancial Datasets APIキー、または条件を満たすBaseウォレット秘密鍵とx402追加パッケージが必要です。投資家エージェント用には、Anthropic、OpenAI、DeepSeek、Google、xAI、Kimi、TypeSafe (Jev) のいずれかのモデルAPIキーが必要です。

## 実行条件

- README記載の簡易導入方法は `pipx install aihf`（または `uv tool install aihf`、`pip install aihf`）の後に `aihf` を実行する方法です。初回に必要なキーを入力し、`~/.hedge-fund/.env` に保存すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `pipx install aihf` を実行し、続けて `aihf` を起動します。初回に必要なデータ提供元のキーとモデルAPIキーを入力します。

## 変更履歴

- 2026-12-04: 初回登録

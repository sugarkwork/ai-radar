---
name: "Grok Trading"
genre: "finance-quant"
url: "https://github.com/iiiichigo0/awesome-grok-trading"
repo: "iiiichigo0/awesome-grok-trading"
license: "MIT"
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
archived: false
flags: ["unverified"]
risk_notes: "READMEは利益や優位性を主張していますが、提示された資料だけでは主張の独立検証、バックテスト結果の具体的な数値・検証条件、実取引での実績を確認できません。取引機能・効果は作者の説明として扱ってください。"
stars: 3
forks: 2
open_issues: 0
size_kb: 3295
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135825058400748023"]
fetched_at: "2026-12-24T03:46:11.131939+00:00"
---

# Grok Trading

## 出来ること

- READMEによると、Grok APIを使う取引ボット6種、4エージェント構成の分析デスク、19個の決定論的リスクルール、24の戦略プレイブック、8種のバックテストを含む。README記載の機能・構成であり、実運用での有効性や収益性は確認されていない。

## 目的・背景

- 作者は、X上の情報を含む市場シグナルの分析と取引リスクの制御を目的として説明している。READMEには、GrokのX検索機能、複数エージェントの議論、Pythonのリスク判定を組み合わせる構成が記載されている。

## 依存関係

- READMEでは、コアのボットとバックテストはPython 3.10以上で動作し、追加のpipインストールは不要とされている。ライブ利用にはXAI_API_KEYが必要。

## 実行条件

- README記載のデモ例: `python bots/x_alpha_desk.py --ticker BTC --demo --dry-run`。バックテスト例: `python backtests/run_all.py --synthetic`。READMEはmacOS/LinuxとWindows PowerShell向けのインストール例も掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従いリポジトリを取得し、Python 3.10以上でデモコマンドを実行する。API接続を伴う利用では、xAIのAPIキー設定が必要と説明されている。実取引の実績や安全性はこの資料から確認できない。

## 変更履歴

- 2026-12-24: 初回登録

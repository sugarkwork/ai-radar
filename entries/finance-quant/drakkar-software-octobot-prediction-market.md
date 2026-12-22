---
name: "OctoBot Prediction Market"
genre: "finance-quant"
url: "https://github.com/Drakkar-Software/OctoBot-Prediction-Market"
flags: ["unverified"]
risk_notes: "利益や安全性に関する記述はREADMEでの作者側の主張で、独立した実績・安全性検証は確認していない。README記載のコピー取引と裁定機能は未完成、Kalshi対応は予定段階。"
repo: "Drakkar-Software/OctoBot-Prediction-Market"
stars: 124
forks: 26
open_issues: 5
size_kb: 43
language: "Python"
created: "2025-12-17"
updated: "2026-03-30"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135080360077881846"]
fetched_at: "2026-12-22T00:20:02.025226+00:00"
---

# OctoBot Prediction Market

## 出来ること

- 公式READMEはPolymarket取引の自動化、コピー取引、ペーパートレード、Telegram連携を紹介している。README上、コピー取引は作業中、裁定ボットは開発中、Kalshi対応は予定段階。利益が出ることや安全性は独立確認されていない。

## 目的・背景

- READMEではOctoBotを基盤に、予測市場の取引戦略を自動化し、UIで設定・監視するプロジェクトとして説明している。

## 依存関係

- README記載のDocker導入方法は、Dockerイメージ `drakkarsoftware/octobot:predictionmarket-stable` を使う。

## 実行条件

- READMEはWindows、macOS、Linux、Raspberry Pi向けの実行ファイルを案内し、DockerまたはPythonによる導入も案内している。Python導入手順の本文は提供されたREADME抜粋では末尾が欠けており、詳細は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のDockerコマンド例：
```sh
docker run -itd --name OctoBot-Prediction-Market -p 80:5001 -v $(pwd)/user:/octobot/user -v $(pwd)/tentacles:/octobot/tentacles -v $(pwd)/logs:/octobot/logs drakkarsoftware/octobot:predictionmarket-stable
```
これはREADMEに記載された手順であり、実行や動作は確認していない。

## 変更履歴

- 2026-12-22: 初回登録

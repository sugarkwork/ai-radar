---
name: "Ongrid"
genre: "agent-framework"
url: "https://github.com/ongridio/ongrid"
repo: "ongridio/ongrid"
license: "AGPL-3.0"
stars: 1365
language: "Go"
created: "2026-05-23"
updated: "2026-12-31"
forks: 299
open_issues: 100
commits_30d: 23
commit_cadence: "daily"
commits_90d: 100
size_kb: 66677
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138386686061253075"]
fetched_at: "2026-12-31T14:48:28.017468+00:00"
---

# Ongrid

## 出来ること

- READMEでは、CoordinatorがSRE・ネットワーク・DBの専門エージェントへ処理を振り分ける機能、アラート起点の自動調査、トポロジーとメトリクス・ログ・トレースを使う根本原因分析、Prometheus・Loki・Tempo・Grafanaとの連携を説明している。SlackやTelegramなどのチャネル、Kubernetes管理、ネットワーク機器管理も機能として記載されている。これらはREADME上の説明であり、独立した動作検証結果ではない。

## 目的・背景

- インフラの状況を理解し、根本原因を調べて対処につなげる運用向けAIエージェントとして紹介されている。

## 依存関係

- READMEはGo・TypeScript・Reactのスタックを示し、組み込み監視構成としてPrometheus・Loki・Tempo・Grafanaを挙げている。モデルはAnthropic・OpenAI・GLM・DeepSeek・Gemini・Kimiを利用者が用意する方式として記載されている。

## 実行条件

- README記載のサーバー向けインストーラーはUbuntu 22.04以降、Debian 12以降、RHEL/Rocky 9を対象とし、AMD64またはARM64のリリースを選ぶ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall手順では、対象アーキテクチャ用のv0.25.0リリースアーカイブを取得して展開し、展開先で `sudo ./install.sh` を実行する。ここでは記載された手順を転記しており、実行確認はしていない。

## 変更履歴

- 2026-12-31: 初回登録

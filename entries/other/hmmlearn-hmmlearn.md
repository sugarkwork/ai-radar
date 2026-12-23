---
name: "hmmlearn"
genre: "other"
url: "https://github.com/hmmlearn/hmmlearn"
repo: "hmmlearn/hmmlearn"
license: "BSD-3-Clause"
stars: 3463
language: "Python"
created: "2014-03-23"
updated: "2024-10-31"
forks: 760
open_issues: 86
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2312
archived: false
flags: ["unverified"]
risk_notes: "READMEはlimited-maintenance modeと明記。投稿にある市場予測・変化検出・バックテスト検証への有効性は確認できていない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:25:00.621599+00:00"
---

# hmmlearn

## 出来ること

- 教師なし学習による隠れマルコフモデル（HMM）の学習と推論を行うアルゴリズム群。READMEは金融予測や市場変化の検出について説明していない。

## 目的・背景

- READMEによると、教師ありHMM学習については別プロジェクトseqlearnを案内している。hmmlearnはlimited-maintenance mode。

## 依存関係

- 利用に必要なものはPython >= 3.6、NumPy >= 1.10、scikit-learn >= 0.16。例の実行にはMatplotlib >= 1.1.1、テストにはpytest >= 2.6.0が必要。

## 実行条件

- インストールにはCコンパイラとPythonヘッダーが必要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyPIからは `pip install --upgrade --user hmmlearn`。リポジトリからは `pip install --user git+https://github.com/hmmlearn/hmmlearn`。

## 変更履歴

- 2026-12-23: 初回登録

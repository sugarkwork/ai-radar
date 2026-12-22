---
name: "grok-god-mode"
genre: "agent-framework"
url: "https://github.com/chuplung/grok-god-mode"
repo: "chuplung/grok-god-mode"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果と実行例は作者による説明であり、独立した動作確認は未実施。実用性と再現性も未確認。"
stars: 57
forks: 4
open_issues: 0
size_kb: 2815
language: "Python"
created: "2026-12-15"
updated: "2026-12-15"
archived: false
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134212428250403233"]
fetched_at: "2026-12-22T10:17:13.636869+00:00"
---

# grok-god-mode

## 出来ること

- READMEでは、Grok BuildとGrok Botを連携し、計画・実装・レビュー・記憶を複数のエージェントとモデルに分担させるツールとして説明されている。SentryやCIの通知からドラフトPRを作るワークフロー、PRレビュー、リポジトリ内の記憶、操作ガードなどを掲げている。これらはREADME上の機能説明で、独立検証済みの結果ではない。

## 目的・背景

- READMEによると、Grok Buildのワークフローやフック、複数モデルの利用機能と、Grok Botの定期実行・イベント起動を接続することを目的としている。

## 依存関係

- READMEにはPython 3.9以降とGrok Build CLIが必要とある。ほかにインストールが必要なものはないとの記載もある。

## 実行条件

- READMEの手順はプロジェクトのルートでインストーラーを実行し、その後Grok Buildで`/hooks-trust`とワークフローコマンドを使う構成。Claude、Gemini、GPTモデルの利用にはPremium以上が必要との説明があり、PlusではGrokおよびComposerの週次プールを使うとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：プロジェクトルートで`curl -fsSL https://raw.githubusercontent.com/chuplung/grok-god-mode/main/install.sh | bash`を実行し、Grok Buildで`/hooks-trust`を実行してから、例として`/ship-it add CSV export to the reports page`を入力する。これはREADME掲載手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録

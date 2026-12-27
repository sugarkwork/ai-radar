---
name: "Open Factory Spec"
genre: "agent-framework"
url: "https://github.com/warpdotdev/open-factory-spec"
repo: "warpdotdev/open-factory-spec"
license: "MIT"
stars: 1894
language: "unknown"
created: "2026-12-09"
updated: "2026-12-18"
forks: 143
open_issues: 9
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 764
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2131932674063302690"]
fetched_at: "2026-12-27T05:58:40.240428+00:00"
---

# Open Factory Spec

## 出来ること

- software factoryを、実行基盤から独立した宣言的な仕様としてMarkdownとYAMLで定義する。READMEの構成例では、factory.yaml、worker定義、runner、automation、webhook、skills、scorer、benchmarkなどを扱う。workerと実行環境、業務workflow、品質評価をまとめ、Blueprintでstage、transition、human gateを定義できる。

## 目的・背景

- 複数のcoding agent、専門worker、repository、trigger、review loopを個別のpromptや設定に分散させず、チームでversion管理・共有し、構成や出力を評価・改善できるようにする仕様として紹介されている。READMEは再現性や性能改善を目的に挙げるが、効果は独立に確認されていない。

## 依存関係

- README本文に明記された必須依存関係は確認できない。仕様上はモデルやagent harness、runner、MCP server、cloud role、managed credentials等を設定できる。

## 実行条件

- READMEではOpen Factory SpecをMarkdownとYAMLによる仕様として説明している。実行にはforeman workerとrunnerを用いる構成が説明され、runnerのOS候補としてLinux、macOS、Windowsが挙げられている。個別の実行環境要件は設定や利用するrunnerに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの構成例に沿ってfactory.yamlを作成し、必要に応じてworkers/<name>/worker.md、stages/<name>.md、runners/<name>.yaml、automations/<name>/automation.mdなどを定義する。Blueprintを使う場合はfactory.yamlにworker、start、stagesと各stageの遷移条件を記述する。具体的な実行コマンドは提示されたREADME範囲では確認できない。

## 変更履歴

- 2026-12-27: 初回登録

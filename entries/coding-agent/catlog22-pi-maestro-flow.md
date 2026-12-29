---
name: "pi-maestro-flow"
genre: "coding-agent"
url: "https://github.com/catlog22/pi-maestro-flow"
repo: "catlog22/pi-maestro-flow"
license: "MIT"
stars: 130
language: "TypeScript"
created: "2026-07-07"
updated: "2026-12-28"
forks: 18
open_issues: 7
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 74
size_kb: 27898
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、GitHub正式版v0.36.0は完全なリリースゲートを通過しておらず、検証はmacOS arm64上の限定条件にとどまる。Windowsはシミュレーションのみで、全プラットフォーム互換性やオンラインモデルでの動作は未検証。README掲載のnpm導入手順はv0.35.1。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137443520239616190"]
fetched_at: "2026-12-29T01:59:50.182786+00:00"
---

# pi-maestro-flow

## 出来ること

- Pi Coding Agent向けのマルチエージェント編成プラグイン。READMEは、複数の子プロセスエージェントの並列実行、DAG依存関係、構造化出力、目標に沿った複数ラウンドの実行、計画作成、永続化知識システム、実行状況の可視化などを機能として挙げている。

## 目的・背景

- READMEでは、単一のPiコーディングエージェントに編成層・並列実行エンジン・可視化機能を加え、協調するエンジニアリングチームのように使うことを目的としている。機能や効果の説明はリポジトリ作者による記述。

## 依存関係

- README記載の前提条件はNode.js 22.19.0以上とPi Coding Agent。Flowのインストールにより、TeammateとCockpitの companion 拡張、およびmaestro-flowなどのnpm依存ライブラリが導入される。

## 実行条件

- READMEのnpm導入例は、Pi Coding Agentをグローバル導入後、`pi install npm:pi-maestro-flow@0.35.1`を実行する手順。GitHub正式版v0.36.0については、READMEが定向検証をmacOS arm64、Pi 1.12.0、Node.js 22.22.0、ローカルモデルに限定し、Windowsは未検証としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`npm install -g --ignore-scripts @earendil-works/pi-coding-agent`でホストを導入し、`pi install npm:pi-maestro-flow@0.35.1`でプラグインを導入。`pi list`でFlow、Teammate、Cockpitの登録を確認し、Piを再起動または拡張機能をreloadして利用する。

## 変更履歴

- 2026-12-29: 初回登録

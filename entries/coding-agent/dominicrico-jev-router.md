---
name: "jev-router"
genre: "coding-agent"
url: "https://github.com/dominicrico/jev-router"
flags: ["unverified"]
risk_notes: "TypeSafe Jevの料金、恒常的な無料枠、利用上限、アカウントやカードの要否はREADMEで確認できない。"
repo: "dominicrico/jev-router"
stars: 22
forks: 3
open_issues: 1
size_kb: 7370
language: "TypeScript"
created: "2026-10-09"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 37
commit_cadence: "monthly"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2132830748084212010"]
fetched_at: "2026-12-16T15:32:14.294309+00:00"
---

# jev-router

## 出来ること

- READMEによると、プロンプト、各ステップ、サブエージェントごとにClaudeモデル（Haiku、Sonnet、Opus、Fable）を選び、推論 effort を制限するClaude Codeプラグイン。モデル選択をプロンプト上部に表示する。作者はベンチマークで費用削減とタスク完了率を報告しているが、ここでは独立に検証していない。

## 目的・背景

- READMEは、簡単な作業にOpus相当の費用をかけず、タスクに応じたモデルを選ぶことを目的として説明している。長時間のwarm sessionでは期待した費用削減にならない場合もあると作者が記載している。

## 依存関係

- Claude Codeプラグイン。既定のTypeSafe Jevを使うにはTypeSafe APIキーが必要で、`/jev key`または`TYPESAFE_API_KEY`で設定する。READMEはLayaとKevも対応バックエンドとして挙げ、それぞれのAPIキー設定について説明している。プロンプトや設定により、プロンプト内容や任意の会話履歴、サブエージェントのタスク文がルーターへ送信される。

## 実行条件

- READMEに記載された導入手順はClaude Codeのプラグインコマンドを使用する。対応OS、必要なClaude Codeのバージョン、その他の実行条件はREADMEで確認できない。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：Claude Codeで`/plugin marketplace add dominicrico/jev-router`を実行し、続けて`/plugin install jev-router@jev-router`を実行する。次に`/jev key <your TypeSafe key>`を実行するか、`TYPESAFE_API_KEY`を設定し、`/jev status`で状態を確認する。READMEでは`lean`プリセットが既定で有効と説明されている。

## 変更履歴

- 2026-12-16: 初回登録

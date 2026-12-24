---
name: "Headless Game Balance"
genre: "coding-agent"
url: "https://github.com/nitzangames/headless-game-balance"
repo: "nitzangames/headless-game-balance"
license: "MIT"
stars: 12
language: "Python"
created: "2026-08-18"
updated: "2026-08-18"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5
archived: false
flags: ["unverified"]
risk_notes: "投稿文は自動シミュレーションによるバランス検証を紹介しているが、このリポジトリのSKILL.mdはゲーム固有のシミュレーターや自動でゲームを検証する機能を提供すると確認できない。READMEはリポジトリのファイル一覧に見当たらず、READMEに基づくOS・依存関係・実行条件の確認はできない。Skillの手順が個別ゲームで実用・再現できるかは未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/xulijian1994/status/2135637682143547488"]
fetched_at: "2026-12-24T11:20:00Z"
---

# Headless Game Balance

## 出来ること

- 固定seedと明示したプレイポリシーでゲームのheadless simulationを行い、勝敗、到達ステージ、スコアや資源などをrunごとに記録して、バランス変更の前後を比較するための手順を示す。ゲーム本体と同じゲームロジックをシミュレーターから呼び出すこと、seedをrun中に変更しないこと、率にはサンプル数とポリシー版を添えることも推奨している。

## 目的・背景

- ゲームの難易度、進行、経済、ドロップなどの調整を、再現可能な実験として扱うためのCodex Skill。固定seedによる比較や一度に一つの仮説を検証する考え方を説明する。

## 依存関係

- リポジトリにはSKILL.md、references、scriptsなどがある。SKILL.mdは最初のポリシー作成前にreferences/simulation-contract.mdを読むよう案内し、JSONL runの集計用にscripts/summarize_runs.pyを参照している。ゲームプロジェクト固有の依存関係は記載を確認できない。

## 実行条件

- シミュレーターがゲーム本体と同じロジックを使えること、乱数が明示的なseed状態から生成されること、時間依存ルールを決定的なstepまたはeventで進められること、設定値をデータとして上書きできることを前提条件として挙げる。GPU、音声デバイス、ウィンドウ、ネットワークなしにrunを完了できることも確認事項。特定OSや実行環境の指定は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 検証したい反証可能な質問と、それに答える指標を決める。2. 名前と版を付けたポリシーをゲームロジックから分離して定義する。3. 固定のseed集合を使い、各runのbalance版・ポリシー版・seed・結果・到達地点・最終資源・所要ターン・失敗理由をJSONとして記録する。4. baselineを保存して一貫した値のまとまりを変更し、同じポリシーとseedで再実行する。5. 集計値とステージ別結果を比較し、結果が変化したseedを確認する。

## 変更履歴

- 2026-12-24: 初回登録

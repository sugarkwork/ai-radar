---
name: "AgentSafeEvo"
genre: "agent-framework"
url: "https://github.com/lalalamdbf/AgentSafeEvo"
repo: "lalalamdbf/AgentSafeEvo"
license: "MIT"
stars: 38
language: "Python"
created: "2026-10-12"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 11
size_kb: 23595
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2134177913541173340"]
fetched_at: "2026-12-22T12:03:42.346564+00:00"
---

# AgentSafeEvo

## 出来ること

- READMEでは、複数ターンのツール操作を通じて攻撃者と防御者を共同進化させる強化学習フレームワークと説明されています。攻撃者がタスク、ツール定義、模擬環境観測を構成し、防御者は悪意ある内容に抵抗しながら正当な要件を満たすよう学習します。直接・間接プロンプトインジェクション、ツール説明への注入、誤情報、有害なツール実行、ユーザー要求のジェイルブレイクの6種類を扱うとしています。

## 目的・背景

- ツールを使うLLMエージェントが、攻撃下でも安全性と正当なタスク遂行を両立するよう訓練することが目的です。README記載の評価表はQwen3-8B、Gemma4-E4B、Qwen3-14Bについて各3回の独立実行の平均±標準偏差を示しています。これはREADME著者による報告値であり、ここで独立に再測定した結果ではありません。

## 依存関係

- 提示されたREADME本文では、具体的な依存パッケージやバージョンを確認できません。

## 実行条件

- 提示されたREADME本文では、必要なOS、ハードウェア、実行環境の具体的な要件を確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはInstallation、Quick start、Training、Evaluationの各節への案内を含みますが、提示された本文では具体的なコマンドや手順を確認できません。コード、モデル、攻撃者SFTデータの公開先として、GitHubリポジトリ、Hugging Faceコレクション、データセットを案内しています。

## 変更履歴

- 2026-12-22: 初回登録

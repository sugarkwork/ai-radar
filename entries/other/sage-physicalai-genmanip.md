---
name: "GenManip"
genre: "other"
url: "https://github.com/Sage-PhysicalAI/GenManip"
repo: "Sage-PhysicalAI/GenManip"
license: "MIT"
stars: 183
language: "Python"
created: "2025-04-22"
updated: "2026-11-28"
forks: 9
open_issues: 8
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 48040
archived: false
flags: ["unverified"]
risk_notes: "The README does not specify exact Isaac Sim, GPU, OS, or dependency version requirements, nor provide detailed installation steps in the supplied text. The claimed 1,500 concurrent instances and 500 RTX 4090 GPUs are project-reported and were not independently verified."
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137837276742688945"]
fetched_at: "2027-01-01T11:48:40.830505+00:00"
---

# GenManip

## 出来ること

- READMEでは、Isaac Sim上でロボット操作タスクのシーン作成、合成データ生成、ベンチマーク実行を行う統合シミュレーション基盤として説明されています。物体・配置・照明・カメラ・テクスチャ・部屋のランダム化、複数ベンチマークの共通API、複数のロボット構成への対応を掲げています。

## 目的・背景

- ロボット操作研究向けに、手作業で作るシーンから大規模なデータセット生成までを一つのワークフローで扱い、タスクやベンチマークを追加・共有できるようにすることを目的として説明されています。

## 依存関係

- READMEに明記されている基盤はNVIDIA Isaac Simです。データ規約としてLeRobot GR00t、データ生成パイプラインとしてcuRoboへの言及があります。必要なバージョンや追加依存関係は、提供されたREADME本文では確認できません。

## 実行条件

- READMEは複数サーバーで多数のIsaac Simインスタンスを実行できると説明し、1,500インスタンスを500台のRTX 4090（48GB）GPUでストレステストしたと報告しています。この数値はREADME上の記述で、独立した実測ではありません。OS、最小GPU要件、Isaac Simの対応版はREADME本文に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文には具体的なインストールコマンドや実行手順はありません。作者はチュートリアルと設定例を案内していますが、詳細な手順はREADME本文から確認できません。

## 変更履歴

- 2027-01-01: 初回登録

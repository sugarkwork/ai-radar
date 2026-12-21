---
name: "Berkeley Agentic Robotics Toolkit (BART)"
genre: "agent-framework"
url: "https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit"
repo: "BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit"
license: "unknown"
stars: 164
language: "unknown"
created: "2026-12-16"
updated: "2026-12-18"
forks: 11
open_issues: 1
commits_30d: 60
commit_cadence: "daily"
commits_90d: 60
size_kb: 156219
archived: false
flags: ["unverified"]
risk_notes: "READMEはベータ版で、モジュール・文書・インターフェースが変更される可能性があると記載。ライセンスと主要実装言語は取得済み情報では不明。カード積みの成功率・所要時間などはREADME上の報告であり、ここでは独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/LuoH45ub/status/2134567486204821929"]
fetched_at: "2026-12-21T04:23:42.635703+00:00"
---

# Berkeley Agentic Robotics Toolkit (BART)

## 出来ること

- READMEでは、ロボット作業の動画からシミュレーションを作るReal-to-sim、タスク文からロボット方策グラフを作るコード生成、シミュレーションのフィードバックによる方策改善、デモデータの整理、グリッパ設計、VABARベンチマークを紹介している。各機能はRoboSimStudio、Graph-as-Policy、agentic-self-learning、ARISE Harness、Agentic Data Curation、Agentic Gripper Design、VABARなどのモジュールに対応する。READMEには実機カード積みの例として48/50回成功、サイクル時間15秒とあるが、これはREADMEの記述。

## 目的・背景

- Berkeley AUTOLabと協力者による、コーディングエージェントがシミュレーション構築、ロボット方策作成・改善、学習データ整理、ハードウェア設計を行うためのオープンツール集として説明されている。ベータ版で開発中。

## 依存関係

- READMEは個別モジュールの依存関係を網羅していない。確認できる範囲ではPython 3.11以上、NVIDIA GPU（Turing以降）、ドライバーR580以降（CUDA 13）が要件。ローカルCUDA Toolkitのインストールは不要と記載されている。

## 実行条件

- README記載の要件はLinux（x86-64またはaarch64）、Python 3.11以上、NVIDIA GPU（Turing以降）、ドライバーR580以降（CUDA 13）。セットアップはClaude CodeやCodexなどのコーディングエージェントにリポジトリのセットアップを依頼し、例示された目的から一つ選ぶ形式。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGetting startedに従い、コーディングエージェントへ「Set up https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit.」と依頼し、Real-to-sim、コード生成、自己改善、データ整理、ハードウェア設計、ベンチマーク、または機能説明の目的を一つ指定する。エージェントはリポジトリのAGENTS.mdとdocs/setup.mdに従うとREADMEに記載されている。

## 変更履歴

- 2026-12-21: 初回登録

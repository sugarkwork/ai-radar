---
name: "RoboSimStudio"
genre: "other"
url: "https://github.com/robosimstudio/robosimstudio"
repo: "robosimstudio/robosimstudio"
license: "Apache-2.0"
stars: 787
language: "Python"
created: "2026-10-12"
updated: "2026-12-08"
forks: 57
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 21
size_kb: 96888
archived: false
flags: ["unverified"]
risk_notes: "動画からの再構築精度や実ロボットでの効果は独立に確認していない。READMEの説明と投稿者の主張として扱う。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131308878025650504"]
fetched_at: "2026-12-27T18:47:51.275071+00:00"
---

# RoboSimStudio

## 出来ること

- スマートフォン動画などから、人やロボットの操作タスクを人またはコーディングエージェントが調整可能なマルチフィジックス・シミュレーションとして再構築する。MuJoCo、VBD、MPM、SuperDex、Genesis、cage cutter、独自ソルバーを同一インターフェースで扱い、制御ステップごとに姿勢・接触力・形状を連携するとREADMEは説明している。

## 目的・背景

- 実際のロボット操作タスクをシミュレーション上に再構築し、検査・調整できるようにするツールキット。READMEは、シミュレーション内で物理パラメーターや空間配置を変え、Graph-as-Policyで成功率やサイクル時間を改善してから実機でポリシーを動かす構想も説明している。効果の独立検証は未確認。

## 依存関係

- READMEはNewton、Warp、MuJoCo Warp、SuperDex、viser、Isaac Lab、PyRoKi、Genesisに着想を得て構築したと記載。実行に必要な依存パッケージの完全な一覧は、このREADMEには記載がない。

## 実行条件

- READMEによるとCPUのみのマシンでも動作する。詳細なインストール条件はREADMEからリンクされている installation guide を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、CodexまたはClaude Codeなどのコーディングエージェントに「https://github.com/robosimstudio/robosimstudio の環境をセットアップし、指定タスクとロボットURDFを使って、指定動画または実演に基づくシミュレーション環境を作成」と指示する。人間が物理・形状の再構築を適宜確認するようREADMEは勧めている。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Galaxea Manipulation Simulator"
genre: "other"
url: "https://github.com/OpenGalaxea/GalaxeaManipSim"
repo: "OpenGalaxea/GalaxeaManipSim"
license: "Apache-2.0"
stars: 48
language: "Python"
created: "2025-08-12"
updated: "2025-08-18"
forks: 7
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 176029
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: API metadata identifies Apache-2.0, while the README license badge says MIT; the applicable license cannot be established from the supplied materials. READMEのライセンスバッジはMITを示す一方、取得済みリポジトリメタデータはApache-2.0。ライセンス表記に食い違いがあるため、適用条件は不明。README本文は途中で終わっており、全機能・依存関係の確認範囲に限りがある。READMEに記載された手順の実行・再現性は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137837276742688945"]
fetched_at: "2027-01-01T11:49:33.546733+00:00"
---

# Galaxea Manipulation Simulator

## 出来ること

- Galaxea R1、R1 Pro、R1 Lite向けに、30以上の環境・17タスクを掲げるシミュレーションベンチマーク、専門家デモ収集・再生、LeRobot形式への変換、Diffusion Policyの学習・評価スクリプトを提供するとREADMEに記載。成功率の記録と任意の動画出力にも対応すると説明されている。

## 目的・背景

- ロボット操作のデモを収集してデータセット化し、ポリシーの学習・評価に使うためのプロジェクト。READMEではGalaxea R1シリーズを対象としている。

## 依存関係

- READMEのインストール手順はPython 3.10のconda環境、Galaxeaシミュレーターのeditable install、指定コミットのLeRobotを案内する。アセット取得にはgdownとunzipを使用。LeRobot変換で動画保存する場合はffmpegが必要と記載。完全な依存一覧は取得したREADME抜粋から確認できない。

## 実行条件

- READMEはLinuxとCUDA GPUを前提条件として掲げ、Python 3.10、CUDA 11.8のバッジを掲載。R1/R1 Pro/R1 Liteの各タスク例とjoint-space、relaxed-IK（EEF-space）コントローラーの対応範囲を説明している。実機での実行・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、condaでPython 3.10環境を作成してリポジトリをeditable installし、指定コミットのLeRobotを別途導入する。続いてGoogle Driveのモデルアセットを取得・展開して`galaxea_sim/assets/`へ配置する。デモ収集は`python -m galaxea_sim.scripts.collect_demos --env-name R1DualBottlesPickEasy --num-demos 100`、再生は`python -m galaxea_sim.scripts.replay_demos --env-name R1DualBottlesPickEasy --target_controller_type bimanual_joint_position --num-demos 100`が例示されている。

## 変更履歴

- 2027-01-01: 初回登録

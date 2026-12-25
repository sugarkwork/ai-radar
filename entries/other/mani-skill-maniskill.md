---
name: "ManiSkill 3"
genre: "other"
url: "https://github.com/mani-skill/ManiSkill"
repo: "mani-skill/ManiSkill"
license: "Apache-2.0"
stars: 3622
language: "Python"
created: "2022-08-02"
updated: "2026-08-04"
forks: 591
open_issues: 190
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 772272
archived: false
flags: ["unverified"]
risk_notes: "GPU並列処理の性能値や実世界ポリシー評価の速度向上はREADMEにあるプロジェクト側の説明で、独立実測としては確認していません。READMEではアセットのライセンスをCC BY-NC 4.0としています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136522109694452063"]
fetched_at: "2026-12-25T23:31:40.706504+00:00"
---

# ManiSkill 3

## 出来ること

- SAPIENを基盤とするロボットシミュレーション・学習フレームワーク。GPU並列の視覚データ収集とシミュレーション、異なるシーンや物体を持つ並列環境、複数のロボット形態と操作タスクの例、タスク構築APIを提供するとREADMEに記載されています。強化学習、模倣学習、VLAモデルのベースラインやsim-to-real例も案内されています。

## 目的・背景

- 操作スキルを重視し、ロボット学習やシミュレーション上のデータ収集・評価に使うオープンソースのフレームワークです。READMEは実世界ポリシーの評価をGPUシミュレーションで高速化する用途も説明していますが、速度向上の値はプロジェクト側の説明です。

## 依存関係

- READMEの基本インストール手順は`mani_skill`とPyTorchのpipインストール、およびレンダリング用Vulkanのセットアップです。詳しい環境条件はインストール文書を参照するよう案内されています。

## 実行条件

- READMEの対応表では、Linux/NVIDIA GPUはCPUシミュレーション・GPUシミュレーション・レンダリングに対応。Windows/NVIDIA GPUとWindows/AMD GPUはCPUシミュレーションとレンダリングに対応し、GPUシミュレーションは非対応。WSLはCPUシミュレーションのみ、macOSはCPUシミュレーションとレンダリングに対応と記載されています。Colab無料枠でGPU並列シミュレーションを試せる案内もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの記載順に、`pip install --upgrade mani_skill`、システムに合うPyTorchの`pip install torch`を実行し、レンダリング用Vulkanをセットアップします。クイックスタート文書とColabノートブックも案内されています。

## 変更履歴

- 2026-12-25: 初回登録

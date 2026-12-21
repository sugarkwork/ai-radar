---
name: "LeRobot"
genre: "other"
url: "https://github.com/huggingface/lerobot"
repo: "huggingface/lerobot"
stars: 29604
forks: 6308
open_issues: 1152
size_kb: 280822
language: "Python"
created: "2024-01-26"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 76
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/LuoH45ub/status/2134567486204821929"]
fetched_at: "2026-12-21T04:24:45.114925+00:00"
---

# LeRobot

## 出来ること

- READMEでは、PyTorch上で実ロボット向けのモデル、データセット、ツールを扱うライブラリと説明されています。ロボット制御の共通インターフェース、LeRobotDataset形式、模倣学習・強化学習・VLAなどのポリシーを提供すると記載されています。

## 目的・背景

- ロボティクスの共有データセットや事前学習済みモデルを利用・提供する際の参入障壁を下げることを目指す、とREADMEにあります。

## 依存関係

- READMEの概要ではPyTorchを使用します。インストールは `pip install lerobot`、基本インストールは軽量で、データセット利用・学習・ロボット記録など用途に応じてextrasを追加する手順が示されています。

## 実行条件

- READMEにはPythonネイティブのインターフェースと、SO-101などの対応ハードウェアが記載されています。個別の対応バージョンや詳細なハードウェア要件はREADME本文で確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の基本手順は `pip install lerobot` の後に `lerobot-info` を実行することです。ACTポリシーを使った学習例として、`lerobot-train --policy.type=act --dataset.repo_id=lerobot/aloha_mobile_cabinet --policy.push_to_hub=false` が示されています。

## 変更履歴

- 2026-12-21: 初回登録

---
name: "SenseNova-RoboRSI"
genre: "agent-framework"
url: "https://github.com/OpenSenseNova/SenseNova-RoboRSI"
flags: ["unverified"]
risk_notes: "README掲載のRoboDojoスコアと実機成功率は独立検証済みの値ではなく、README上の報告。"
repo: "OpenSenseNova/SenseNova-RoboRSI"
stars: 1492
forks: 176
open_issues: 2
size_kb: 116690
language: "Python"
created: "2026-10-09"
updated: "2026-12-04"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126434550834253870"]
fetched_at: "2027-01-02T00:22:07.633926+00:00"
---

# SenseNova-RoboRSI

## 出来ること

- モデル、プロンプト、スキル、ツール/MCPを共有ランタイムに接続し、環境固有の実行・採点を保ったままエージェントを評価する。READMEはSenseNova-RoboRSI-27Bについて、VLAポリシーの軌跡確認や、目標姿勢・グリッパー制御コードの作成を説明している。

## 目的・背景

- 実行トレースとタスクのフィードバックを使ってエージェントシステムを改善するRSIの枠組み。Harness最適化中はモデルパラメーターを固定し、候補変更を再テストして検証済みの改善を次の版へ反映するとREADMEにある。

## 依存関係

- Quick StartはLinux/WSL、Python 3.10–3.12、Dockerを案内し、必要に応じてGPUサポートを準備するよう記載。runtime依存関係はリポジトリの extras からインストールする。

## 実行条件

- READMEのQuick Startに記載された環境はLinux/WSL、Python 3.10–3.12、Docker。GPUサポートは必要な場合に準備する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで仮想環境を作成・有効化し、runtime extrasをインストールする。
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[runtime]'
```

## 変更履歴

- 2027-01-02: 初回登録

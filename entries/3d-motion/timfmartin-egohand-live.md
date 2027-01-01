---
name: "egohand-live"
genre: "3d-motion"
url: "https://github.com/timfmartin/egohand-live"
repo: "timfmartin/egohand-live"
license: "Apache-2.0"
stars: 15
language: "Python"
created: "2026-11-13"
updated: "2026-12-02"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 11
size_kb: 1422
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能・対応タスク・動作確認はリポジトリ作者の報告であり、独立検証ではない。Isaac Sim連携の追加手順はREADME抜粋に含まれず未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/tokufxug/status/2126132652218708403"]
fetched_at: "2027-01-01T10:41:43.637974+00:00"
---

# egohand-live

## 出来ること

- 単眼カメラ映像から両手を追跡し、OpenXRの26関節形式でZeroMQ配信する。READMEはRT-DETR検出、左右トラッカー、EgoHand、平滑化による構成を説明している。Isaac Sim／Isaac LabではSharpa WaveロボットハンドやFranka FR3 Duo、グリッパー操作、デモ記録用のシーンとドライバーを提供すると記載。

## 目的・背景

- ヘッドセットやデータグローブを使わず、机上に置いたカメラとIsaac Simを動かすGPUで手の遠隔操作とロボット学習用デモ収集を行うことを目的としている。カメラを頭上後方相当の位置に置き、頭部装着映像で学習したEgoHandを利用する設計と説明されている。

## 依存関係

- READMEのセットアップ手順は、Ubuntu 24.04、Python 3.12、NVIDIAドライバー595／CUDA 13、Isaac Sim 6.2／Isaac Lab 3.0を使用したと記載。手追跡のセットアップは上流EgoHandと依存物・モデルを取得し約12 GB、Isaac連携側はSharpa WaveモデルとIsaac Sim用パッケージをセットアップする。

## 実行条件

- README記載のテスト環境はRTX 3080 TiノートPCで、追跡とIsaac Simを同一機で実行。追跡のみRTX 5090でも試したと作者が報告。カメラはRealSense D405またはウェブカメラを想定し、通常のウェブカメラではレンズ校正と机上ボードによるカメラ姿勢校正の手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、`git clone https://github.com/timfmartin/egohand-live && cd egohand-live`、`bash scripts/setup.sh`、仮想環境有効化、必要なら`egohand-live slim-ckpt`を実行。次に`preview`と`calibrate-camera`、`calibrate-desk-board`でカメラを準備し、`egohand-live run`にintrinsics、extrinsics、checkpointを指定して追跡する。Isaac Sim連携は`bash scripts/setup_isaac.sh`後、READMEにある`isaac/sharpa_hands.py`等を実行する。

## 変更履歴

- 2027-01-01: 初回登録

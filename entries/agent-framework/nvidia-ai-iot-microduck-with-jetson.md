---
name: "Microduck with Jetson"
genre: "agent-framework"
url: "https://github.com/NVIDIA-AI-IOT/Microduck-with-Jetson"
repo: "NVIDIA-AI-IOT/Microduck-with-Jetson"
stars: 1
forks: 0
open_issues: 0
size_kb: 7801
language: "Python"
created: "2026-12-08"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135334390771151016"]
fetched_at: "2026-12-23T02:10:29.878948+00:00"
---

# Microduck with Jetson

## 出来ること

- Jetson上のAIエージェントにテキストで指示し、シミュレーション上のMicroduckを移動・旋回・姿勢変更させたり、カメラ映像について質問したりできます。ダッシュボードではカメラ映像、ToFグリッド、会話、ツールの動作を確認でき、移動中に停止を指示できます。README記載の機能説明です。

## 目的・背景

- 物理Microduckなしで、Jetsonがシミュレーションのセンサーデータを処理し、Isaac Simへ動作指令を返すhardware-in-the-loop構成を用意します。READMEによると、同じアプリケーションは物理Microduckにも対応します。

## 依存関係

- ワークステーション側はIsaac Sim 6.2.0、Docker、NVIDIA Container Toolkitを使用します。Jetson側はHermes、Nemotron E2B、Pollenサービスなどをセットアップします。画像質問用のVLMは別途用意して接続します。Cosmos3-EdgeとTensorRT Edge-LLMは別途案内される任意のレシピです。

## 実行条件

- README記載の要件は、x86-64 Ubuntu 24.04とNVIDIA RTX GPUを備えたワークステーション、およびJetPack 7.2 / L4T R39.2、aarch64 Ubuntu 24.04、CUDA 13.2、NVIDIA Vulkanドライバーを備えたJetson Orin Nanoです。インストール時のインターネット接続、ワークステーションからJetsonへのSSH、ダッシュボードを開くブラウザーも必要です。選択するVLMには個別の実行・メモリー要件があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 両方のホストで同じリポジトリをcloneします。ワークステーションでは `bash scripts/setup_workstation.sh`、Jetsonでは `bash scripts/setup_jetson.sh` を実行します。VLMセットアップガイドに従って互換サーバーのURLとモデルIDを設定した後、ワークステーションから `python3 scripts/jetson_hil.py jetson@JETSON_IP` を起動します。ダッシュボードでモデルとコントローラーの準備完了、カメラ映像、ToFグリッドを確認します。これはREADMEに記載された手順で、実機での動作確認は未実施です。

## 変更履歴

- 2026-12-23: 初回登録

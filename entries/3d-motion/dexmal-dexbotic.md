---
name: "Dexbotic"
genre: "3d-motion"
url: "https://github.com/dexmal/dexbotic"
repo: "dexmal/dexbotic"
license: "MIT"
stars: 2973
language: "Python"
created: "2025-10-17"
updated: "2026-11-11"
forks: 247
open_issues: 6
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 35075
archived: false
flags: ["unverified"]
risk_notes: "READMEが示す推奨環境はUbuntu 20.04/22.04、学習はGPU 8基推奨、展開は1基。README記載のベンチマーク値はプロジェクト側の報告であり、独立検証済みの結果ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131679273589367159"]
fetched_at: "2026-12-27T10:48:44.021987+00:00"
---

# Dexbotic

## 出来ること

- PyTorch上でVLAモデルの事前学習、ファインチューニング、推論、評価を行うための開発ツールボックス。READMEではπ0、CogACT、OFT、MemVLAなどを挙げ、UR5、Franka、ALOHA向けの統一データ形式と展開スクリプトを説明している。

## 目的・背景

- 具現化知能の研究向けに、複数のVLAアルゴリズムを統一的に扱う開発環境を提供することを目的としている。クラウドとローカルの学習に対応するとREADMEで説明している。

## 依存関係

- READMEのクイックスタートではDocker、Conda環境、pipによる編集可能モードでのインストールを案内している。フレームワークはPyTorch。

## 実行条件

- README記載のシステム要件はUbuntu 20.04または22.04。GPUはRTX 4090、A100、H100を推奨し、学習は8基、展開は1基を推奨。Blackwell GPU向けには dexmal/dexbotic:c130t28 イメージを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、公式リポジトリをcloneし、GPUを有効にしたDockerコンテナを起動して、コンテナ内で `conda activate dexbotic` と `pip install -e .` を実行する流れ。

## 変更履歴

- 2026-12-27: 初回登録

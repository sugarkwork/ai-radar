---
name: "cs2.c"
genre: "other"
url: "https://github.com/Infatoshi/cs2.c"
repo: "Infatoshi/cs2.c"
license: "MIT"
stars: 295
language: "Cuda"
created: "2026-12-11"
updated: "2026-12-11"
forks: 30
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 9947
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値や機能は作者側の説明で、独立した実測・動作確認は未確認です。実機での再現性も未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2131627807818338542"]
fetched_at: "2026-12-27T12:03:28.173245+00:00"
---

# cs2.c

## 出来ること

- READMEによると、NVIDIA GPU向けのCS2エンジンとレイトレーサーを実装し、7つのActive Dutyマップ、492個の3Dモデル、移動・戦闘・手榴弾の物理、GPU上のボーンスキニング、CUDAおよびOptiX 9の描画経路を備えるとされています。これらの機能・性能はREADME記載の作者側の説明で、独立検証は未確認です。

## 目的・背景

- READMEは、ゲームのシミュレーションを大規模並列で実行する用途を説明しています。マルチエージェント強化学習や世界モデルの学習に使えるという位置づけは投稿者の説明であり、READMEにある機能記述と、独立に確認された利用実績とは区別してください。

## 依存関係

- READMEには、NVIDIA GPU向けのCUDA環境が前提として記載されています。OptiX 9のヘッダーは別途取得する外部SDKで、リポジトリには含まれないと説明されています。実際のCS2マップやモデルをコンパイルするには、利用者自身のSteam版CS2ファイルが必要です。

## 実行条件

- README記載の対応GPUはNVIDIA Ampere、Ada、Hopper、Blackwellです。ゼロVPKのスモークテストは `make -j16`、続けて `make test GPU=0` で実行する手順です。GPUアーキテクチャはMakefileが `nvidia-smi` で検出し、`CUDA_ARCH` で上書きできると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してディレクトリへ移動し、`make -j16`、`make test GPU=0` を実行します。実マップとモデルを使う場合は、READMEが案内する `docs/SETUP.md` の手順に従い、利用者自身のSteam版CS2ファイルを用意します。設定は `config.yaml` に集約され、C APIの案内は `docs/CLI.md` にあります。

## 変更履歴

- 2026-12-27: 初回登録

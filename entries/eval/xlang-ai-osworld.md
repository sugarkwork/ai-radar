---
name: "OSWorld"
genre: "eval"
url: "https://github.com/xlang-ai/OSWorld"
repo: "xlang-ai/OSWorld"
license: "Apache-2.0"
stars: 3349
language: "Python"
created: "2023-10-16"
updated: "2026-12-27"
forks: 634
open_issues: 103
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 128127
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、ARM Linuxにネイティブ対応するDockerゲスト／公開QEMUコンテナのビルド手順、Apptainerバックエンド、AzureのVM割り当て・クリーンアップ実装、およびすぐ起動できるAzure VHDは提供されないと説明されている。利用環境ごとの制約に注意。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138304605997928805"]
fetched_at: "2026-12-31T20:36:21.849386+00:00"
---

# OSWorld

## 出来ること

- 仮想デスクトップ環境を用意し、デスクトップ操作エージェントの評価を実行する。READMEではVMware、VirtualBox、Docker、Modalの利用手順を案内している。

## 目的・背景

- デスクトップ環境でタスクを実行するエージェント向けのベンチマークおよび実行環境として公開されている。READMEはOSWorld-Verifiedの更新について、評価シグナルの改善やAWSでの並列化対応を説明している。

## 依存関係

- README記載のVMware/VirtualBox構成ではPython 3.10以上と`requirements.txt`の依存関係をインストールする。Docker構成ではDockerが必要で、KVM対応環境を推奨。Modal構成では`modal>=1.6.0`をインストールし、`modal setup`で認証する。

## 実行条件

- READMEは、デスクトップ等の非仮想化ホストでVMwareまたはVirtualBoxを使う構成、仮想化サーバーでDockerを使う構成、Modal VM Sandboxesを使う構成を記載。Apple siliconではVMware FusionとUbuntu ARMゲストを案内し、Windowsゲストのダウンロードはx86-64のみと説明。ARM Linux向けネイティブDockerゲスト／公開QEMUコンテナのビルド手順、Apptainerバックエンド、AzureのVM割り当て・クリーンアップ実装と起動可能なAzure VHDはないと明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerの場合、DockerとKVM対応環境を用意し、`DesktopEnv`初期化時に`provider_name`を`docker`、`os_type`を`Ubuntu`または`Windows`に指定する。Modalの場合は`pip install 'modal>=1.6.0'`、`modal setup`、`python -m desktop_env.providers.modal.setup --os Ubuntu`を実行後、`python quickstart.py --provider_name modal --headless true`で評価を実行する。VMware/VirtualBox構成はリポジトリをcloneし、Python 3.10以上の環境で`pip install -r requirements.txt`を実行してVMware等を設定する。

## 変更履歴

- 2026-12-31: 初回登録

---
name: "robomimic"
genre: "other"
url: "https://github.com/ARISE-Initiative/robomimic"
repo: "ARISE-Initiative/robomimic"
license: "MIT"
stars: 1637
language: "Python"
created: "2021-08-06"
updated: "2026-08-09"
forks: 449
open_issues: 45
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 63705
archived: false
flags: ["unverified"]
risk_notes: "依存関係の詳細と必要な実行環境条件はREADMEの範囲では確定できません。Docker例はPython 3.9、Miniconda、robosuite、PyTorchを含む環境を示しますが、各環境での動作は未確認です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137837276742688945"]
fetched_at: "2027-01-01T11:48:33.232586+00:00"
---

# robomimic

## 出来ること

- ロボット操作領域の実演データセットと、そこから学習するオフライン学習アルゴリズムを提供するフレームワーク。READMEは模倣学習およびオフライン強化学習の研究・ベンチマーク用途を説明しています。

## 目的・背景

- ロボット学習を利用しやすく再現可能にし、研究者や実務者がタスクやアルゴリズムを比較し、ロボット学習アルゴリズムを開発できるようにすることを目指すとREADMEに記載されています。

## 依存関係

- READMEのDocker環境例にはPython 3.9、Miniconda、robosuite、PyTorchが含まれます。個別の依存バージョンやDockerを使わない場合の依存関係は、添付READMEからは確認できません。

## 実行条件

- READMEにはDockerでのCPU実行例と、GPUが利用可能な場合のGPU実行例があります。実機環境での動作は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker手順は、リポジトリのDockerfileから `docker build -t robomimic .` でイメージを作り、CPUでは `docker run -it robomimic`、GPUが利用可能なら `docker run --gpus all -it robomimic` で起動します。インストール不要のColabデモへの案内もあります。

## 変更履歴

- 2027-01-01: 初回登録

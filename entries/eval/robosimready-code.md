---
name: "RoboSimReady"
genre: "eval"
url: "https://github.com/RoboSimReady/code"
repo: "RoboSimReady/code"
license: "unknown"
stars: 7
language: "Python"
created: "2026-11-24"
updated: "2026-12-21"
forks: 2
open_issues: 1
commits_30d: 29
commit_cadence: "daily"
commits_90d: 33
size_kb: 3094
archived: false
flags: ["unverified"]
risk_notes: "README記載の対象バージョンはMuJoCo 4.0.0、Isaac Sim 6.2.0。実環境での再現性や投稿にあるベンチマーク件数・評価実行数は、この資料だけでは独立確認していない。READMEにライセンスの記載がなく、ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130278728169079178"]
fetched_at: "2027-01-01T23:45:52.932830+00:00"
---

# RoboSimReady

## 出来ること

- MuJoCoまたはIsaac Sim向けに、実観測からロボットが扱えるシミュレーションを構築するコーディングエージェントを評価する。トラックは、動画とスケール基準から部屋を作るscenes、写真または動画から剛体・変形物体を作るobjects、校正済み2本の動画から記録済みロボット実演のシーンを作るdemos。出力は固定された評価プロトコルに基づき、トラックとシミュレーションエンジンごとに採点される。

## 目的・背景

- 生成されたシミュレーションがシミュレーション上で読み込めるか、物理的に成立するか、ロボットのタスクに使えるかを評価するベンチマーク。READMEは、提出物のsimulation-ready判定、ロボットの成功判定、0〜100点のスコア、失敗すべき対照条件を評価プロトコルの構成要素として説明している。これらはREADMEの説明であり、独立した実測結果ではない。

## 依存関係

- README記載のセットアップはconda環境ファイルによる環境作成後、`pip install -e ".[test]"`。ベンチマークデータはHugging Faceから4アーカイブ（合計6.4 GB）を取得する。エージェント生成にはDocker、ホストでログイン済みのClaude Code、Codex CLIまたはOpenCode、および生成用Dockerイメージが必要。Isaac Sim評価にはNVIDIA Container Toolkitも必要。

## 実行条件

- README記載のシミュレーション版はMuJoCo 4.0.0またはIsaac Sim 6.2.0。Isaac SimはDocker上で公式イメージ`nvcr.io/nvidia/isaac-sim:6.2.0`を使い、GPUを必要とする。MuJoCoはGPUなしでも動作し、GPUがあると描画が速くなるとREADMEにある。実行用CLIは`robosimready`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、`conda env create -f environment.yml && conda activate robosimready`、`pip install -e ".[test]"`、`robosimready download --url RoboSimReady/benchmark`でデータを取得し、`robosimready evaluate path/to/run`で評価する。生成から行う場合はDockerイメージをビルドし、`robosimready generate`にトラック、エンジン、対象ID、エージェントCLI、モデル、予算を指定する。

## 変更履歴

- 2027-01-02: 初回登録

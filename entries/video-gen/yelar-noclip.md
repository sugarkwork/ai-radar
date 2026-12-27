---
name: "noclip: Backroomsのプレイ可能なニューラルワールドモデル"
genre: "video-gen"
url: "https://github.com/Yelar/noclip"
repo: "Yelar/noclip"
license: "Apache-2.0"
stars: 21
language: "Python"
created: "2026-11-21"
updated: "2026-11-28"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 5146
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・動作特性は作者の説明。独立した実機検証は行っていない。Mac向け手順ではPyTorchのインストール指定がREADMEに見当たらず、環境構築の詳細は不明。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2124550223590838563"]
fetched_at: "2026-12-27T04:07:59.723437+00:00"
---

# noclip: Backroomsのプレイ可能なニューラルワールドモデル

## 出来ること

- キー・マウス操作と直近の画面を入力として、ニューラルネットワークが次の画面を生成するプレイ可能なBackrooms風ワールドモデル。READMEでは、マップやゲームエンジンが画面の裏で動くのではなく、歩行に応じて部屋を生成すると説明している。操作にはW/A/S/D、Shift、F、レベル選択などがある。

## 目的・背景

- 手続き型シミュレーターの18レベルから学習し、プレイ時にはそのシミュレーターを使わずに画面を生成する構成。READMEによると、モデルは211Mパラメーターで、512×288ピクセル、毎秒10フレームを想定している。ドアやエンティティの出現は安定しないとREADMEに記載されている。

## 依存関係

- README記載の実行要件はGit、Python 3.12、約4 GBの空きメモリがあるNVIDIA GPU。Windowsの手順ではPyTorch 2.8.0のCUDA 12.8向けwheelを指定し、requirements.txtをインストールする。Linux/Macの手順ではrequirements.txtをインストールする。学習用ツールの一部にはtorchvisionとlpipsが必要。

## 実行条件

- リポジトリをcloneして仮想環境を作成し、依存関係をインストールした後、`python -m wm.play`（Windowsでは`py -3.12 -m venv venv`等のREADME記載手順に従う）で起動する。初回起動時にHugging Faceから2.2 GBのモデルを取得するとREADMEにある。LinuxではNVIDIA GPUでモデルをコンパイルし、MacではApple GPUを使うと説明されている。CPU実行も可能だが、README記載では12コアCPUで1フレーム約2.5秒。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux/Mac向け手順は、`git clone https://github.com/Yelar/noclip`、`cd noclip`、`python3 -m venv venv`、`venv/bin/python -m pip install -r requirements.txt`、`venv/bin/python -m wm.play`。低速GPU向けの設定例として`venv/bin/python -m wm.play --steps 8`も記載されている。Windows向けのコマンドはREADMEを参照。

## 変更履歴

- 2026-12-27: 初回登録

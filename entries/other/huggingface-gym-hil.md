---
name: "gym-hil"
genre: "other"
url: "https://github.com/huggingface/gym-hil"
repo: "huggingface/gym-hil"
stars: 244
forks: 60
open_issues: 21
size_kb: 6399
language: "Python"
created: "2025-04-09"
updated: "2026-12-10"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134939431257907383"]
fetched_at: "2026-12-21T13:29:40.888286+00:00"
---

# gym-hil

## 出来ること

- MuJoCoベースのFranka Panda環境で立方体の把持を扱う。ゲームパッドやキーボードで方策の操作に介入できる。介入時はinfoのis_interventionとteleop_actionを参照できる。

## 目的・背景

- 人間が学習中の行動を上書きするHuman-in-the-Loop強化学習向けの環境集。READMEではLeRobotと組み合わせた実演収集や対話的学習を紹介している。

## 依存関係

- READMEの例はPython 3.10を使用する。環境はGymnasiumとMuJoCoを利用し、動画保存例ではNumPyとimageioを使用する。

## 実行条件

- READMEは仮想環境の作成とPyPIまたはソースからのインストールを案内する。遠隔操作にはゲームパッドまたはキーボードを使用でき、コントローラーの割り当てはJSONで変更できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `conda create -y -n gym_hil python=3.10` を実行し、`conda activate gym_hil` で有効化する。
2. `pip install gym-hil` を実行する。
3. リポジトリの例を使う場合はソースを取得し、ルートで `pip install -e .` を実行する。
4. `python examples/test_teleoperation.py` を実行する。キーボードでは `--use-keyboard` を付ける。
5. 設定を変える場合は `--controller-config path/to/controller_config.json` を付ける。

## 変更履歴

- 2026-12-22: 初回登録

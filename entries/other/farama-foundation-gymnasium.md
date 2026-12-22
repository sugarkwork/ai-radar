---
name: "Gymnasium"
genre: "other"
url: "https://github.com/Farama-Foundation/Gymnasium"
repo: "Farama-Foundation/Gymnasium"
stars: 12934
forks: 1577
open_issues: 133
size_kb: 450326
language: "Python"
created: "2022-09-08"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 74
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134511108891275353"]
fetched_at: "2026-12-21T10:03:06.671440+00:00"
---

# Gymnasium

## 出来ること

- 強化学習環境を共通 API で生成・操作できる。Classic Control、Box2D、Toy Text、MuJoCo などの環境群を紹介している。環境の観測、報酬、終了・打ち切り情報を取得できる。

## 目的・背景

- 学習アルゴリズムと環境間のインターフェースを標準化し、強化学習アルゴリズムの開発・比較を支援する。OpenAI Gym の fork で、環境のバージョン番号を変更管理に用いる。

## 依存関係

- 基本パッケージは pip install gymnasium で導入する。環境群ごとの追加依存関係には gymnasium[atari] などの extras を使用する。全環境の依存関係を一括導入する gymnasium[all] もあるが、一部はシステムによって導入が難しいと README は述べる。

## 実行条件

- Python 環境が必要。基本パッケージには全環境の依存関係は含まれない。具体的な Python バージョンと OS 要件は添付 README の本文からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. pip install gymnasium を実行する。
2. 以下の README の例で CartPole-v1 を操作する。
```python
import gymnasium as gym
env = gym.make("CartPole-v1")
observation, info = env.reset(seed=42)
for _ in range(1000):
    action = env.action_space.sample()
    observation, reward, terminated, truncated, info = env.step(action)
    if terminated or truncated:
        observation, info = env.reset()
env.close()
```

## 変更履歴

- 2026-12-22: 初回登録

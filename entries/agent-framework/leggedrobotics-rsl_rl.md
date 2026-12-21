---
name: "RSL-RL"
genre: "agent-framework"
url: "https://github.com/leggedrobotics/rsl_rl"
repo: "leggedrobotics/rsl_rl"
stars: 3210
forks: 731
open_issues: 34
size_kb: 588
language: "Python"
created: "2021-10-18"
updated: "2026-12-14"
archived: false
license: "unknown"
commits_30d: 12
commits_90d: 37
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:14:53.418208+00:00"
---

# RSL-RL

## 出来ること

- 公式READMEによると、RSL-RLはロボット研究向けのGPU加速・軽量な学習ライブラリです。PPO、SAC、Student-Teacher Distillationなどの手法と、複数GPUでの学習に対応すると説明されています。Isaac Lab、Legged Gym、mjlab、MuJoCo Playgroundで利用されています。

## 目的・背景

- 大規模で複雑なライブラリを変更する負担を抑え、研究者が新しいアイデアを試作・検証しやすくすることを目的としています。追加アルゴリズムやモデルなどは主にコミュニティ提供で、extrasブランチに案内されています。

## 依存関係

- READMEはPython 3.9以降を前提とし、利用する環境ライブラリが仮想環境を作成している場合は、その環境を有効化してからインストールするよう案内しています。

## 実行条件

- READMEに記載された条件はPython 3.9以降です。Isaac Labなどの環境ライブラリが用意した仮想環境を使う場合は、インストール前に有効化します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存ライブラリとして使う場合は、Python 3.9以降の環境で `pip install rsl-rl-lib` を実行します。開発用に導入する場合は、公式READMEの手順に従い、リポジトリをcloneしてディレクトリに移動し、`pip install -e .` を実行します。

## 変更履歴

- 2026-12-21: 初回登録

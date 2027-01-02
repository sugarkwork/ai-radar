---
name: "MyoSuite"
genre: "3d-motion"
url: "https://github.com/MyoHub/myosuite"
repo: "MyoHub/myosuite"
license: "Apache-2.0"
stars: 1351
language: "Python"
created: "2021-11-17"
updated: "2027-01-01"
forks: 198
open_issues: 71
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 642343
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/thegreatest_sv/status/2126385819086729300"]
fetched_at: "2027-01-02T09:44:46.321015+00:00"
---

# MyoSuite

## 出来ること

- MuJoCo物理エンジンを使う筋骨格系シミュレーション環境とタスクを提供する。READMEでは指・肘の制御、補助装置、手の操作、歩行、全身制御、筋肉条件の比較などを例示している。

## 目的・背景

- READMEによると、生体力学、神経科学、機械学習、スポーツ医学、リハビリテーション分野の研究者や実務者向け。

## 依存関係

- MuJoCoを使う。READMEの基本例はPython 3.11以上でのインストールを案内し、Python 3.10〜3.14をサポートと記載。CPUでの強化学習には[rl]追加機能、GPU用mjlabには[mjlab]追加機能が示されている。

## 実行条件

- READMEの最初のシミュレーション例はGPUとディスプレイ不要。ソースからのGPU実行はNVIDIA GPU、LinuxまたはWindows向けとして記載され、macOSはApple SiliconとARM64版Pythonが必要。GPU用[mjlab]追加機能はPython 3.13以下。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `python -m pip install "myosuite>=3.2.0"` を実行し、Pythonで `from myosuite import make_env`、`env = make_env("myoElbowPose1D6MRandom-v0")` として環境を作成する。`env.reset(seed=0)` の後に `env.step(env.action_space.sample())` を1回実行し、最後に `env.close()` を呼ぶ例がREADMEにある。

## 変更履歴

- 2027-01-02: 初回登録

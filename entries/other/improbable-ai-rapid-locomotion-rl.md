---
name: "Rapid Locomotion via Reinforcement Learning"
genre: "other"
url: "https://github.com/Improbable-AI/rapid-locomotion-rl"
repo: "Improbable-AI/rapid-locomotion-rl"
license: "unknown"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは取得済み情報では確定できない。READMEは再配布コードが元のライセンスを保持すると説明しているが、個別の利用条件は確認が必要。 GitHub APIでライセンスを確認できていません。"
stars: 304
forks: 50
open_issues: 2
size_kb: 49317
language: "Python"
created: "2022-06-28"
updated: "2023-07-20"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:15:10.081797+00:00"
---

# Rapid Locomotion via Reinforcement Learning

## 出来ること

- READMEによると、MIT Mini CheetahとUnitree Go1をサポートし、論文「Rapid Locomotion via Reinforcement Learning」のGrid Adaptive Curriculumとteacher-student学習方式を実装している。学習には `scripts/train.py`、学習済みエージェントの評価には `scripts/play.py` を使う。これらはREADMEに記載された機能であり、ここでは独立に実行確認していない。

## 目的・背景

- READMEは、このリポジトリを「Rapid Locomotion via Reinforcement Learning」論文（Robotics: Science and Systems, 2022）の実装として紹介している。脚式ロボットのシミュレーション環境は legged gym を基盤とし、シミュレータに NVIDIA Isaac Gym、学習コードに rsl_rl を利用する。

## 依存関係

- README記載の主な依存は NVIDIA Isaac Gym Preview 3、PyTorch 1.10.0（CUDA 11.3版）、torchvision 0.11.1（CUDA 11.3版）、torchaudio 0.10.0（CUDA 11.3版）。Docker利用時はNVIDIAからIsaac Gymパッケージを取得し、無料NVIDIAアカウントが必要とREADMEにある。ネイティブ環境ではIsaac GymのPythonパッケージと、このリポジトリの `mini_gym` パッケージをeditable installする手順が記載されている。

## 実行条件

- READMEのDocker手順はUbuntu 18.04または20.04のマシンを指定している。ネイティブ手順ではPyTorch 1.10とCUDA 11.3を指定。既定設定で学習するには約12GBのGPUメモリが必要とREADMEに記載され、足りない場合は並列シミュレーション環境数（既定値4000）を減らす方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのネイティブ手順では、PyTorch 1.10のCUDA 11.3版を導入し、Isaac Gym Preview 3を展開して `isaacgym_lib/python` で `pip install -e .` を実行、その後リポジトリで `pip install -e .` を実行する。環境確認は `python scripts/test.py`。学習は `python scripts/train.py`、学習済みモデルの評価は `python scripts/play.py`。これは公式README掲載の手順で、実行結果は未確認。

## 変更履歴

- 2026-12-21: 初回登録

---
name: "Habitat-Lab"
genre: "agent-framework"
url: "https://github.com/facebookresearch/habitat-lab"
repo: "facebookresearch/habitat-lab"
license: "MIT"
stars: 3217
language: "Python"
created: "2019-02-04"
updated: "2026-05-07"
forks: 694
open_issues: 390
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 284318
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、v0.3.4より後はMeta内部チームによる公式の積極的な開発・保守を終了。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137345288264176101"]
fetched_at: "2026-12-28T13:18:36.143561+00:00"
---

# Habitat-Lab

## 出来ること

- 屋内環境でのembodied AIタスクを定義し、エージェントを構成して学習・評価するための高水準ライブラリ。READMEではナビゲーション、物体の再配置、指示追従、質問応答、人間追従などのタスク例を挙げている。人がシミュレーターと対話し、データ収集や学習済みエージェントとの対話を行う枠組みも提供すると説明されている。

## 目的・背景

- 多様な屋内embodied AIタスクの開発と、タスクを実行するエージェントの学習・評価を支援する。機能の説明は公式READMEに基づく。

## 依存関係

- コアシミュレーターとしてHabitat-Simを使用。READMEのインストール手順ではconda、Python 3.9、CMake 3.14.0を指定し、habitat-baselinesは追加要件を含む別パッケージとして案内されている。

## 実行条件

- READMEの例ではPython 3.9以上、CMake 3.14以上を要求。Habitat-Simをインストール後、habitat-labをeditable installする手順が示されている。シミュレーション例ではテスト用3Dシーンとpoint-goal navigationデータセットを別途取得する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のconda環境を作成して有効化し、Habitat-Simをインストールする。公式リポジトリをstableブランチでcloneして `pip install -e habitat-lab` を実行する。ベースラインも使う場合は `pip install -e habitat-baselines` を追加する。動作例として `python examples/example.py` が掲載されている。

## 変更履歴

- 2026-12-28: 初回登録

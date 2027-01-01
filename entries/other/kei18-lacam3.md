---
name: "LaCAM3"
genre: "other"
url: "https://github.com/Kei18/lacam3"
repo: "Kei18/lacam3"
license: "MIT"
stars: 139
language: "C++"
created: "2023-12-25"
updated: "2026-10-11"
forks: 39
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 29017
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・適用規模は著者の説明であり、独立した実測としては確認していない。利用条件として、商用利用時は可能なら作者へ連絡してほしいとの希望があるが、READMEは制限ではないと明記している。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138817493313671219"]
fetched_at: "2027-01-01T22:27:51.976324+00:00"
---

# LaCAM3

## 出来ること

- MAPF（複数エージェント経路探索）向けの探索ベースアルゴリズムLaCAM*を実行できる。READMEは1,000超のエージェントを含む大規模な問題例に対応できると説明している。C++17実装で、実行例では入力シナリオ・マップとエージェント数などを指定し、結果を `build/result.txt` に保存する。

## 目的・背景

- 「Engineering LaCAM*: Towards Real-Time, Large-Scale, and Near-Optimal Multi-Agent Pathfinding」（AAMAS-24）のコードリポジトリ。READMEではLaCAMの第3世代と位置付けている。

## 依存関係

- ビルドにはCMake 3.16以上が必要。実験スクリプトの実行にはJulia 1.7以上が必要。

## 実行条件

- C++17コードをサブモジュール込みで取得し、CMakeとmakeでビルドする。実験のセットアップは約10分かかる場合があるとREADMEに記載。動作環境の一般的な要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone --recursive https://github.com/Kei18/lacam3.git && cd lacam3` の後、`cmake -B build && make -C build` でビルドする。例として `build/main -i assets/random-32-32-10-random-1.scen -m assets/random-32-32-10.map -N 300 -v 3` を実行し、`build/main --help` で引数を確認できる。

## 変更履歴

- 2027-01-01: 初回登録

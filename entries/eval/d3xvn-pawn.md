---
name: "Pawn"
genre: "eval"
url: "https://github.com/d3xvn/pawn"
repo: "d3xvn/pawn"
license: "MIT"
stars: 398
language: "Python"
created: "2026-12-06"
updated: "2026-12-12"
forks: 37
open_issues: 8
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 4236
archived: false
flags: ["unverified"]
risk_notes: "強さやベンチマーク値はREADMEで作者が報告した結果で、独立実測ではない。README自身がStockfish Eloの過大評価要因と比較条件の違いを説明しているため、結果は記載された条件と caveat を添えて扱う。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RoundtableSpace/status/2130191898358825321"]
fetched_at: "2027-01-02T03:13:08.158524+00:00"
---

# Pawn

## 出来ること

- 作者のREADMEによると、Pawnは盤面を入力として1回のforward passで指し手を選ぶ、探索なしのチェスモデル。別モードとしてPUCTによる木探索も用意されている。ブラウザー上でローカル実行できるとREADMEに記載。

## 目的・背景

- 作者は、100万パラメータ未満の探索なしチェスモデルを作る目的で開発したと説明。READMEには、学習を単一のMacBook（M4 Pro）で約10時間行い、Lichessの公開評価データベースにあるStockfish評価を利用したと記載されている。

## 依存関係

- READMEの記載範囲では、通常の探索なし利用に必要な依存関係は特定できない。Lc0/Maiaとの対局には `brew install lc0` とリンク先のネットワークファイルが必要と記載されている。

## 実行条件

- READMEはブラウザーでモデルを利用でき、モデルが利用者の端末上で動作すると説明している。学習例の環境はMacBook（M4 Pro）。Lc0/Maia対局にはmacOS向けのHomebrew手順とネットワークファイルが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の探索モード実行例は `uv run play.py weights/pawn-1m --search mcts --nodes 256 --levels 3000 --games 100 --movetime 2 --procs 12`。Maiaとの対局例は `uv run play.py weights/pawn-1m --search mcts --nodes 256 --lc0 maia-1900.pb.gz --lc0-nodes 256`。README記載のコマンド例であり、ここでは実行確認していない。

## 変更履歴

- 2027-01-02: 初回登録

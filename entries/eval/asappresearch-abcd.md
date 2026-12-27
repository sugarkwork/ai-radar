---
name: "Action-Based Conversations Dataset (ABCD)"
genre: "eval"
url: "https://github.com/asappresearch/abcd"
repo: "asappresearch/abcd"
license: "MIT"
stars: 96
language: "Python"
created: "2021-03-30"
updated: "2022-01-26"
forks: 32
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 74377
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2136990200169414750"]
fetched_at: "2026-12-27T03:05:49.226478+00:00"
---

# Action-Based Conversations Dataset (ABCD)

## 出来ること

- ABCDデータセットを使い、Action State Tracking（AST）とCascading Dialogue Success（CDS）の学習・評価を行う手順がREADMEにあります。タスク指向対話のインテント分類、次の行動選択、行動予測、値の補完、発話ランキングに関するデータを含みます。

## 目的・背景

- READMEによると、ABCDは企業ポリシーに沿った複数段階の手順を必要とする対話を扱うデータセットです。READMEは人間同士の対話が1万件超、55種類のユーザーインテントを含むと説明しています。

## 依存関係

- READMEには依存パッケージの一覧がありません。

## 実行条件

- README記載の手順では、`data/abcd_v1.1.json.gz`を展開し、`run.sh`の実行内容を調整してから`sh run.sh`を実行します。READMEは、データ準備と学習が`main.py`を通じて実行されると説明しています。OSや必要な依存パッケージの詳細はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `data/abcd_v1.1.json.gz`を`gunzip`等で展開します。
2. `run.sh`内の該当行を有効化またはコメントアウトして実行内容を選びます。CDSの初回実行では、READMEの指示に従い`embed.py`を実行する行を有効化します。
3. シェルで`sh run.sh`を実行します。タスクは`--task ast`または`--task cds`で選び、評価は`--do-eval`で有効化します。

## 変更履歴

- 2026-12-27: 初回登録

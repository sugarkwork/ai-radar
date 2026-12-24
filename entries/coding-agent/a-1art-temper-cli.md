---
name: "temper-cli"
genre: "coding-agent"
url: "https://github.com/A-1Art/temper-cli"
flags: ["unverified"]
risk_notes: "ベンチマーク値はREADMEに記載された作者公表値で、独立検証および評価条件の詳細は未確認です。"
repo: "A-1Art/temper-cli"
stars: 1
forks: 0
open_issues: 0
size_kb: 365
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136075668714860972"]
fetched_at: "2026-12-24T19:13:18.504288+00:00"
---

# temper-cli

## 出来ること

- READMEによると、候補Python実装をk個生成し（既定では1件をgreedy、残りをsampling）、公開pytestで候補ごとに評価します。失敗候補にはTracebackを使った修復を1回行い、テストに通った候補をAST正規化後の多数決で選びます。READMEはHumanEval+、LiveCodeBench v6、MBPP-60のスコアも掲載していますが、これらは作者の公表値です。

## 目的・背景

- 小規模なTemper-Qwen3-0.6B-Agentを使い、複数候補の生成、公開テストによる評価、失敗候補の修復を組み合わせるローカル実行ランナーです。

## 依存関係

- READMEのインストール手順は`pip install -r requirements.txt`です。個別の依存パッケージやバージョンは、提示されたREADME本文には記載されていません。

## 実行条件

- READMEにはPythonスクリプトを実行する例と、公開pytestファイルの用意が示されています。既定の候補数は8、候補ごとのpytestタイムアウトは10秒です。候補コードは一時ディレクトリで直接実行され、OSレベルのVMやコンテナには隔離されないため、信頼できない入力やテストではサンドボックスコンテナ内で実行するようREADMEが注意しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneして`pip install -r requirements.txt`を実行します。
2. 対象関数を`solution`からimportする公開pytestファイルを用意します。
3. `python temper_cli.py --model A1Art/Temper-Qwen3-0.6B-Agent --prompt "..." --tests test_substring.py --k 8 --temp 0.70 --out winner.py`のように実行します。Thinking modeが既定です。Direct modeは`--no-think`を指定します。ThinkingTruncatedErrorが出た場合は`--max-new-tokens`を増やすか`--no-think`に切り替える方法がREADMEに記載されています。

## 変更履歴

- 2026-12-24: 初回登録

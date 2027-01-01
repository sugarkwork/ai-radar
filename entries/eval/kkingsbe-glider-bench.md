---
name: "GliderBench"
genre: "eval"
url: "https://github.com/kkingsbe/glider-bench"
repo: "kkingsbe/glider-bench"
license: "MIT"
stars: 23
language: "Python"
created: "2026-12-19"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 82
commit_cadence: "daily"
commits_90d: 82
size_kb: 9355
archived: false
flags: ["unverified"]
risk_notes: "Docker Compose構成はDockerデーモンを操作できるとREADMEに記載されています。READMEは入力内で末尾が途中までのため、記載されていない条件は確認していません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2137785187928772850"]
fetched_at: "2027-01-01T08:35:26.485658+00:00"
---

# GliderBench

## 出来ること

- グライダー設計ファイル、発射速度・角度、限られた練習回数を使い、エージェントがテレメトリを参照して設計を改訂する評価環境です。SoarSimは6自由度飛行、空力荷重、構造破損、風をシミュレーションし、Mission Controlはモデル実行のキュー、ツール呼び出し、飛行リプレイ、クラス別比較を提供するとREADMEにあります。モデルやWebサーバーを使わずに設計を飛行・採点することもできます。

## 目的・背景

- エージェントが自ら設計したグライダーをどこまで飛ばせるかを評価します。評価スコアはシミュレーション飛行を表すもので、READMEは実機の性能評価とは区別しています。

## 依存関係

- READMEのFirst flight手順ではuvを使用し、Python 3.11を固定、Python依存関係をロックすると記載されています。この手順にはAPIキー、Node.js、Dockerは不要です。Mission Controlをソースから構築する場合はNode.js 24が必要です。

## 実行条件

- READMEのFirst flightでは、リポジトリのルートで `uv sync --locked`、`uv run soarsim validate examples/reference_chuck_v2.yaml`、`uv run soarsim fly examples/reference_chuck_v2.yaml --wind calm --out runs/first`、`uv run gliderbench eval examples/reference_chuck_v2.yaml --class chuck --out eval_out/chuck` を実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のFirst flight手順に従い、uvを導入して上記コマンドを実行します。`runs/first/telemetry.csv` で練習飛行のテレメトリを確認できます。評価出力にはJSONスコアカードとHTMLリプレイも含まれます。

## 変更履歴

- 2027-01-01: 初回登録

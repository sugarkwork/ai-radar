---
name: "Black-it: ABMパラメータ較正ツールボックス"
genre: "finance-quant"
url: "https://github.com/bancaditalia/black-it"
repo: "bancaditalia/black-it"
license: "AGPL-3.0"
stars: 61
language: "Python"
created: "2022-05-17"
updated: "2026-06-11"
forks: 1
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 33791
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:50:43.793720+00:00"
---

# Black-it: ABMパラメータ較正ツールボックス

## 出来ること

- エージェントベースモデルやシミュレーションのパラメータ較正に使うPythonツールボックスです。サンプラーが候補パラメータを提案し、モデルを実行し、損失関数でシミュレーション結果と実データの適合度を評価する処理を繰り返します。READMEでは経済、疫学、生物学、物流などのモデルを扱えると説明されています。

## 目的・背景

- ABMのパラメータ探索や較正に使える、再利用可能で拡張可能な基盤を提供することを目的としています。

## 依存関係

- READMEには依存パッケージの一覧は記載されていません。

## 実行条件

- Python 3.9以降が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、`pip install black-it`でPyPI版をインストールします。GitHubから入れる場合は`pip install git+https://github.com/bancaditalia/black-it.git#egg=black-it`を使います。サンプルを試すにはリポジトリをcloneして`examples`フォルダに移動し、同梱のスクリプトやノートブックを使います。READMEの例では、モデル、パラメータ範囲、サンプラー、損失関数を指定して`Calibrator`を初期化し、`calibrate(n_batches=15)`を呼び出します。READMEは例の実行に約30秒かかると記載しています。

## 変更履歴

- 2026-12-22: 初回登録

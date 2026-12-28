---
name: "PyBroker"
genre: "finance-quant"
url: "https://github.com/edtechre/pybroker"
repo: "edtechre/pybroker"
license: "unknown"
stars: 3757
language: "Python"
created: "2023-01-16"
updated: "2026-12-21"
forks: 479
open_issues: 11
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 39
size_kb: 9052
archived: false
flags: ["unverified"]
risk_notes: "投稿の「次の3日間を予測」「注文を実行」などの主張は、確認したREADMEでは裏付けられない。READMEの例はバックテストとwalkforward分析で、実取引の実績や利益を示すものではない。ライセンス表示はREADMEに「Apache 2.0 with Commons Clause」とある一方、取得済みリポジトリ情報ではunknownのため、適用条件は要確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Naiivy9/status/2137532770268188879"]
fetched_at: "2026-12-28T14:13:03.908217+00:00"
---

# PyBroker

## 出来ること

- 機械学習を使うアルゴリズム取引戦略の作成、バックテスト、評価を支援するPythonフレームワーク。複数銘柄・時間足、walkforward分析、ブートストラップによる指標、Optunaによるパラメータ最適化、データやモデルのキャッシュ、並列計算をREADMEで案内している。

## 目的・背景

- Pythonと機械学習を使った取引戦略の開発・調整・評価を支援する目的で公開されている。READMEにはAIエージェントがPyBrokerで戦略やバックテストを書くためのskillsも記載されている。

## 依存関係

- READMEではバックテストエンジンにNumPyとNumbaを使用し、パラメータ最適化にOptunaを利用すると説明している。

## 実行条件

- README記載の対応環境はPython 3.11以降、Windows・Mac・Linux。pip install -U lib-pybrokerでインストールする手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Strategyにデータソースと期間を指定し、add_executionで売買ルールを登録してbacktestを呼び出す。モデル利用例ではpybroker.modelで学習関数を登録し、walkforwardを実行する。例にある期間・銘柄・売買条件は説明用で、結果や収益性の実証ではない。

## 変更履歴

- 2026-12-28: 初回登録

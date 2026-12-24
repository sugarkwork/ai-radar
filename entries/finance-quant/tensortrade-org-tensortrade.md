---
name: "TensorTrade"
genre: "finance-quant"
url: "https://github.com/tensortrade-org/tensortrade"
repo: "tensortrade-org/tensortrade"
license: "Apache-2.0"
stars: 7373
language: "Python"
created: "2019-07-30"
updated: "2026-02-19"
forks: 1353
open_issues: 50
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 63739
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: Python要件について、Quick Startの「Python 3.12+」とInstallation欄の「Python 3.11 or 3.12」が食い違う。 README内でPython要件が「3.12+」と「3.11 or 3.12」の両方で記載されており、対象バージョンを確定できない。READMEに記載された実験結果は、提示された資料だけでは期間・手数料を含む検証条件を確認できないため、効果の根拠として扱っていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135867295469629848"]
fetched_at: "2026-12-24T05:20:09.525564+00:00"
---

# TensorTrade

## 出来ること

- 強化学習エージェントを構築、学習、評価するためのPythonフレームワーク。環境、行動方式、報酬関数、データフィードを組み合わせて取引システムを作成できる。READMEにはRay RLlibを使った学習例と、Optunaによるハイパーパラメータ最適化の例が挙げられている。

## 目的・背景

- アルゴリズム取引の強化学習を試すためのコンポーザブルな部品を提供する。READMEはBTC/USDでのPPO実験結果を掲載しているが、ここでは独立に再現・検証された結果として扱わない。

## 依存関係

- READMEのQuick StartではPython 3.12+を要求し、インストールにはpipを使う。Ray/RLlibを使う学習ではexamples/requirements.txtの追加インストールを案内している。

## 実行条件

- READMEにはPython 3.12で仮想環境を作成し、pip install -e . の後に examples/training/train_simple.py を実行する手順がある。一方、別のInstallation欄ではPython 3.11または3.12と記載されているため、Python要件はREADME内で不一致。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例は、Python 3.12の仮想環境を作成して有効化し、pip install -e . を実行、その後 python examples/training/train_simple.py を実行する流れ。Ray/RLlibを使う場合は、先に pip install -r examples/requirements.txt を追加する。

## 変更履歴

- 2026-12-24: 初回登録

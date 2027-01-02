---
name: "CVXPY"
genre: "finance-quant"
url: "https://github.com/cvxpy/cvxpy"
flags: ["unverified"]
risk_notes: "投稿にあるAAPL/MSFTの配分結果、分析期間、精度、ソルバー速度の主張は、添付READMEでは確認できていない。"
repo: "cvxpy/cvxpy"
stars: 6461
forks: 1309
open_issues: 285
size_kb: 230977
language: "C++"
created: "2013-07-01"
updated: "2027-01-02"
archived: false
license: "Apache-2.0"
commits_30d: 38
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/EthanLinAI/status/2130226322354163811"]
fetched_at: "2027-01-02T01:35:56.424005+00:00"
---

# CVXPY

## 出来ること

- 凸最適化、混合整数凸最適化、幾何計画、準凸計画、非線形計画をモデル化できる。CVXPY自体はソルバーではなく、Clarabel、SCS、OSQP、HiGHSなどを利用する。

## 目的・背景

- ソルバーが要求する標準形に直接合わせる代わりに、数学に沿った自然な形で最適化問題を記述するPython埋め込み型モデリング言語。READMEは機能を説明しているが、投稿にあるポートフォリオ配分や比較結果は確認していない。

## 依存関係

- README記載の依存関係はPython >= 3.11、Clarabel >= 0.5.0、OSQP >= 1.0.0、SCS >= 3.2.4.post1、NumPy >= 2.0.0、SciPy >= 1.13.0、highspy >= 1.11.0、sparsediffpy >= 0.10.0。追加ソルバーは別途インストールが必要。

## 実行条件

- READMEにはPyPIから`pip install cvxpy`、またはconda-forgeから`conda install -c conda-forge cvxpy`で導入する方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `import cvxpy as cp`で読み込み、変数、目的関数、制約を定義して`cp.Problem(...)`を作成し、`prob.solve()`を呼び出す。最適値は変数の`.value`で取得できる。

## 変更履歴

- 2027-01-02: 初回登録

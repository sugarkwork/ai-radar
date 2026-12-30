---
name: "SymPy"
genre: "other"
url: "https://github.com/sympy/sympy"
repo: "sympy/sympy"
license: "unknown"
stars: 15258
language: "Python"
created: "2010-04-30"
updated: "2026-12-30"
forks: 6042
open_issues: 6227
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 198765
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/AKhomssi/status/2138199664637985032"]
fetched_at: "2026-12-30T16:26:58.059542+00:00"
---

# SymPy

## 出来ること

- SymPyはPythonで利用する記号数学ライブラリ。READMEの例では、記号変数を使った式の級数展開を実行している。投稿者は、歯車速度の式の導出や機械的制約の記号解法に使えると述べているが、READMEにはその具体例はない。

## 目的・背景

- 数式をPython上で扱うためのライブラリ。機械系のモデル化・検証に組み込む用途は、元投稿者が示した利用案。

## 依存関係

- READMEには一般利用時の依存関係の一覧は記載されていない。

## 実行条件

- Pythonから利用でき、READMEには `pip install sympy` またはAnacondaでの導入手順が記載されている。対応Python版などの詳細はREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install sympy` で導入し、Pythonで `from sympy import Symbol, cos` のように読み込む。READMEの例では `x = Symbol('x')` と式を作成し、`e.series(x, 0, 10)` で級数展開している。

## 変更履歴

- 2026-12-30: 初回登録

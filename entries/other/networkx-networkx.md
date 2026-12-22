---
name: "NetworkX"
genre: "other"
url: "https://github.com/networkx/networkx"
repo: "networkx/networkx"
license: "unknown"
stars: 17485
language: "Python"
created: "2010-09-06"
updated: "2026-12-22"
forks: 3762
open_issues: 287
commits_30d: 37
commit_cadence: "daily"
commits_90d: 72
size_kb: 98647
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135409277150105915"]
fetched_at: "2026-12-22T23:11:55.882053+00:00"
---

# NetworkX

## 出来ること

- 複雑ネットワークの作成・操作、およびその構造・ダイナミクス・機能の研究に使うPythonパッケージです。公式READMEには、重みを指定して無向グラフの2点間の最短経路を求める例があります。

## 目的・背景

- 複雑ネットワークの構造、ダイナミクス、機能を扱うためのパッケージとして説明されています。

## 依存関係

- READMEでは依存パッケージの一覧は確認できません。オプション依存関係を含めて導入するコマンドとして `pip install networkx[default]` が示されています。

## 実行条件

- Pythonパッケージです。READMEにはPythonバージョン別の要件やOS条件の説明はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install networkx` で導入します。例では `import networkx as nx`、`nx.Graph()` で無向グラフを作り、`add_edge` で重み付き辺を追加した後、`nx.shortest_path(G, "A", "D", weight="weight")` で最短経路を求めています。

## 変更履歴

- 2026-12-22: 初回登録

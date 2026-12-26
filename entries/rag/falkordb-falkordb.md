---
name: "FalkorDB"
genre: "rag"
url: "https://github.com/FalkorDB/FalkorDB"
repo: "FalkorDB/FalkorDB"
stars: 10593
forks: 624
open_issues: 1055
size_kb: 703036
language: "Rust"
created: "2023-07-20"
updated: "2026-12-26"
archived: false
license: "unknown"
commits_30d: 81
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136725449552359687"]
fetched_at: "2026-12-26T15:14:26.462004+00:00"
---

# FalkorDB

## 出来ること

- 公式READMEは、ノードと属性付きリレーションシップを扱うProperty Graph、OpenCypher互換のクエリ言語、および疎行列による隣接行列表現と線形代数を使ったクエリ実行を説明している。低レイテンシや性能上の効果はREADMEにある開発者側の説明で、ここでは独立した実測結果として扱わない。

## 目的・背景

- READMEでは、LLM向けの高性能なKnowledge Graphを作り、情報を高速に届けることを目標としている。生成AI、エージェントメモリ、クラウドセキュリティ、詐欺検出への利用も掲げている。

## 依存関係

- READMEの既定Dockerイメージは、FalkorDBグラフモジュール付きのValkeyを実行すると説明されている。Pythonの例ではFalkorDB Pythonクライアントを使用する。

## 実行条件

- README記載のDocker起動例は、ポート6379と3000を公開し、`./data`を`/var/lib/falkordb/data`にマウントして`falkordb/falkordb`イメージを起動する。Docker以外のOS別条件はこのREADME抜粋では確認できない。RedisベースのFalkorDBイメージが`./data`を書き込んだ場合は、再利用前にRedisからValkeyへの移行ガイドに従うよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのDockerコマンドでFalkorDBを起動する。2. `falkordb` Pythonクライアントから`FalkorDB(host='localhost', port=6379)`に接続し、`select_graph`でグラフを選ぶ。3. `g.query(...)`にCypher形式のCREATEやMATCHクエリを渡して、ノード・リレーションの作成や検索を行う。具体例は公式READMEのMotoGPグラフ作成・検索例を参照。

## 変更履歴

- 2026-12-26: 初回登録

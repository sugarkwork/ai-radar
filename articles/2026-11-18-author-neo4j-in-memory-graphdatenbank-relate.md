---
name: "Neo4j In-Memory-Graphdatenbank Relate"
genre: "article"
url: "https://security-storage-und-channel-germany.de/neo4j-in-memory-graphdatenbank-relate/"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "記事にあるopenCypher 100%・GQL 97%超の適合率は、対象版と測定条件を独立確認できていない。性能や幻覚低減もNeo4jの主張として扱う。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/JjungSscg/status/2122887498745409838"]
fetched_at: "2026-12-23T10:47:47.089650+00:00"
---

# Neo4j In-Memory-Graphdatenbank Relate

## テーマ

- Jakob JungによるRelateの紹介記事。Rust製の組み込みグラフDBを、エージェントの記憶、ローカルなグラフ検索、MCP接続に利用する構成を説明する。

## 著者の主張

- 記事はNeo4jの説明として、インプロセスの実行、Cypherによるベクトル検索とグラフ走査の併用、MCP・CLI・Bolt・HTTP Query API v2、永続化用WAL、構造化エラーと結果件数制限を紹介する。性能や回答精度の改善は企業側の説明として掲載されている。

## 裏取り・注意点

- 公式READMEでRust、Cypher、MCP、CLI、メモリ・ディレクトリ・単一ファイルの保存方式、Apache-2.0を確認。READMEは作業データがメモリに収まることを前提とし、複数テナント向けサーバーとしての利用には制約がある。READMEにはCLIとPythonの例がある。記事の適合率と性能数値については測定条件を確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（Jakob Jung、2026年11月18日）、Neo4jの11月11日付発表、relatedb/relateの公式README。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Milvus"
genre: "rag"
url: "https://github.com/milvus-io/milvus"
repo: "milvus-io/milvus"
stars: 46931
forks: 4381
open_issues: 1805
size_kb: 417265
language: "Go"
created: "2019-09-16"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135409277150105915"]
fetched_at: "2026-12-22T23:13:44.791996+00:00"
---

# Milvus

## 出来ること

- ベクトルデータベースとして、テキスト・画像などの非構造データのベクトルを整理して検索する。READMEでは、メタデータフィルタリングやハイブリッド検索、複数のベクトルインデックス種別にも対応すると説明されています。性能や規模に関する記述はREADMEの説明であり、ここでは独立に検証していません。

## 目的・背景

- AIアプリケーションで扱う非構造データのベクトル検索を提供するプロジェクトです。READMEによると、分散構成と単一マシン向けStandaloneモードがあり、Pythonで試すための軽量版Milvus Liteも案内されています。

## 依存関係

- QuickstartではPython SDKの`pymilvus`を使用します。Milvus Liteを使う場合のインストール例は`pip install 'pymilvus[milvus-lite]'`です。

## 実行条件

- READMEには、ローカルファイルを指定してMilvus Liteを使う方法と、稼働中のMilvusサーバーまたはZilliz Cloudのエンドポイント・認証情報を指定して接続する方法があります。Pythonのバージョン要件や対応OSは、添付READMEの該当箇所では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartにある手順です。`pip install -U pymilvus`でPython SDKを導入し、`from pymilvus import MilvusClient`でクライアントを読み込みます。Milvus Liteを使う場合は`pymilvus[milvus-lite]`を導入し、`MilvusClient("milvus_demo.db")`でローカルDBを指定します。次に`create_collection(collection_name="demo_collection", dimension=768)`でコレクションを作成し、`insert`でデータを挿入、`search`でクエリベクトルを検索します。READMEのコード例は埋め込み関数`embedding_fn`と挿入データ`data`を別途用意する前提です。

## 変更履歴

- 2026-12-22: 初回登録

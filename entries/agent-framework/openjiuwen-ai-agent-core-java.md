---
name: "openJiuwen Core Java"
genre: "agent-framework"
url: "https://github.com/openJiuwen-ai/agent-core-java"
repo: "openJiuwen-ai/agent-core-java"
license: "Apache-2.0"
stars: 210
language: "Java"
created: "2026-04-09"
updated: "2026-12-30"
forks: 17
open_issues: 96
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 56179
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるツールとスキルの安全管理強化は、添付READMEでは確認できない。READMEに記載がないことを反証とは扱わず、この機能の詳細は不明。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138413624540680541"]
fetched_at: "2026-12-31T01:50:38.638635+00:00"
---

# openJiuwen Core Java

## 出来ること

- READMEでは、ReActAgentとWorkflowAgentによるエージェント構築、ワークフローの編成、LLM呼び出しとツール利用、非同期並列グラフ実行を紹介している。コンポーネントの並行実行、ストリーム処理、状態の中断・再開、複数のストレージ方式も記載されている。

## 目的・背景

- Javaで大規模言語モデルアプリケーションを構築するためのopenJiuwenフレームワーク向け開発ツールキットとして説明されている。投稿にあるツールとスキルの安全管理機能は、添付READMEからは確認できない。

## 依存関係

- READMEの環境要件はJava 17以上、Maven 3.9以上。CoreのMilvusグラフストア、またはContext EvolverのMilvus永続化を使う場合は、io.milvus:milvus-sdk-java:2.6.22を追加するよう記載されている。

## 実行条件

- READMEではWindows、Linux、macOSに対応すると記載。Java 17以上とMaven 3.9以上が必要。ビルド例はリポジトリをcloneした後、mvn clean install -DskipTestsを実行する手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、ソースからビルドする場合はリポジトリをcloneし、agent-core-javaディレクトリでmvn clean install -DskipTestsを実行する。アプリケーションでは公開Core POMをdependencyManagementにimportし、同じバージョンのCore JARを依存関係に加える。

## 変更履歴

- 2026-12-31: 初回登録
